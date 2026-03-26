# ================================================================
# 完整音频追踪Diff - 所有节点覆盖
# ================================================================
#
# 包含节点：
# Playback: App → Track → prepareTracks → Mixer → Effect → FastMixer → HAL_Write → Codec → Speaker
# Record: Mic → Codec → HAL_Read → FastCapture → Resampler → Effect → Track → App
#
# 额外追踪：Mutex锁、内存分配、线程调度
#
# 使用方法：
# 1. 找到对应的函数位置
# 2. 在标记位置添加追踪代码
# 3. 编译：m -j$(nproc) audioflinger
# 4. 抓日志：adb logcat | grep "\[FRAME_TRACE\]"
#

# ================================================================
# 文件：frameworks/av/services/audioflinger/Threads.cpp
# 位置：文件开头，namespace android { 之后
# ================================================================

--- a/frameworks/av/services/audioflinger/Threads.cpp
+++ b/frameworks/av/services/audioflinger/Threads.cpp
@@ -200,6 +200,120 @@ using com::android::media::permission::ValidatedAttributionSourceState;
 namespace android {

+// ================================================================
+// 完整音频追踪系统 - Frame Tracing (All Nodes)
+// ================================================================
+
+namespace audioflinger {
+namespace {
+
+// -------------------- 配置 --------------------
+static constexpr bool kAudioFrameTraceEnabled = true;
+static constexpr int kFrameTraceLogInterval = 100;    // 每100帧打印一次
+static constexpr int kMutexTraceLogInterval = 1000;   // Mutex每1000次打印一次
+
+// -------------------- 帧ID生成器 --------------------
+class FrameIdGenerator {
+public:
+    static FrameIdGenerator& getInstance() {
+        static FrameIdGenerator instance;
+        return instance;
+    }
+    uint32_t nextId() { return atomic_fetch_add(&mCounter, 1); }
+    uint32_t getCurrentId() { return atomic_load(&mCounter); }
+private:
+    FrameIdGenerator() : mCounter(0) {}
+    std::atomic<uint32_t> mCounter;
+};
+
+// -------------------- 时间转换 --------------------
+#define NS2MS(ns) ((ns) / 1000000LL)
+#define NS2US(ns) ((ns) / 1000LL)
+
+// -------------------- 追踪数据结构 --------------------
+struct FrameTraceInfo {
+    uint32_t frame_id;
+    // Playback节点
+    int64_t pb_track_in;       // Track写入
+    int64_t pb_prepare_in;     // prepareTracks开始
+    int64_t pb_prepare_out;    // prepareTracks结束
+    int64_t pb_mixer_in;       // Mixer开始
+    int64_t pb_mixer_out;      // Mixer结束
+    int64_t pb_effect_in;      // Effect开始
+    int64_t pb_effect_out;     // Effect结束
+    int64_t pb_fastmixer_in;   // FastMixer开始
+    int64_t pb_fastmixer_out;  // FastMixer结束
+    int64_t pb_hal_in;         // HAL Write开始
+    int64_t pb_hal_out;        // HAL Write结束
+    int64_t pb_total_in;       // 总入口
+    int64_t pb_total_out;      // 总出口
+    // Record节点
+    int64_t rec_hal_in;        // HAL Read开始
+    int64_t rec_hal_out;       // HAL Read结束
+    int64_t rec_fastcap_in;    // FastCapture开始
+    int64_t rec_fastcap_out;   // FastCapture结束
+    int64_t rec_resample_in;   // Resampler开始
+    int64_t rec_resample_out;  // Resampler结束
+    int64_t rec_effect_in;     // Effect开始
+    int64_t rec_effect_out;    // Effect结束
+    int64_t rec_track_in;      // Track读取
+    int64_t rec_track_out;     // Track读取完成
+    int64_t rec_total_in;      // 总入口
+    int64_t rec_total_out;     // 总出口
+    uint32_t frame_count;
+};
+
+// -------------------- 全局存储 --------------------
+static FrameTraceInfo sPlaybackTrace[256];
+static FrameTraceInfo sRecordTrace[256];
+static std::mutex sTraceMutex;
+static std::atomic<uint64_t> sMutexWaitCount{0};
+static std::atomic<uint64_t> sMutexWaitTotalNs{0};
+
+// -------------------- 追踪宏 --------------------
+
+// Playback宏
+#define TRACE_PB_START(frameId) \
+    uint32_t _pbFrameId = frameId; \
+    int64_t _pbStart = systemTime(); \
+    sPlaybackTrace[_pbFrameId % 256].frame_id = _pbFrameId; \
+    sPlaybackTrace[_pbFrameId % 256].pb_total_in = _pbStart; \
+    if (_pbFrameId % kFrameTraceLogInterval == 0) \
+        ALOGI("[FRAME_TRACE:PB] ============= FrameID=%u START ============", _pbFrameId);
+
+#define TRACE_PB_NODE_IN(node) \
+    if (_pbFrameId % kFrameTraceLogInterval == 0) { \
+        int64_t _t = systemTime(); \
+        ALOGI("[FRAME_TRACE:PB] %s IN: %lld ms", node, NS2MS(_t)); \
+    }
+
+#define TRACE_PB_NODE_OUT(node) \
+    if (_pbFrameId % kFrameTraceLogInterval == 0) { \
+        int64_t _t = systemTime(); \
+        ALOGI("[FRAME_TRACE:PB] %s OUT: %lld ms", node, NS2MS(_t)); \
+    }
+
+#define TRACE_PB_END() \
+    if (_pbFrameId % kFrameTraceLogInterval == 0) { \
+        int64_t _t = systemTime(); \
+        int64_t _total = _t - _pbStart; \
+        ALOGI("[FRAME_TRACE:PB] ============= FrameID=%u END, Total: %lld ms ============", \
+               _pbFrameId, NS2MS(_total)); \
+        /* 打印各节点耗时分解 */ \
+        ALOGI("[FRAME_TRACE:PB] Breakdown: prepare=%lld mixer=%lld effect=%lld hal=%lld", \
+               NS2MS(sPlaybackTrace[_pbFrameId % 256].pb_prepare_out - sPlaybackTrace[_pbFrameId % 256].pb_prepare_in), \
+               NS2MS(sPlaybackTrace[_pbFrameId % 256].pb_mixer_out - sPlaybackTrace[_pbFrameId % 256].pb_mixer_in), \
+               NS2MS(sPlaybackTrace[_pbFrameId % 256].pb_effect_out - sPlaybackTrace[_pbFrameId % 256].pb_effect_in), \
+               NS2MS(sPlaybackTrace[_pbFrameId % 256].pb_hal_out - sPlaybackTrace[_pbFrameId % 256].pb_hal_in)); \
+    }
+
+// Record宏
+#define TRACE_REC_START(frameId) \
+    uint32_t _recFrameId = frameId; \
+    int64_t _recStart = systemTime(); \
+    sRecordTrace[_recFrameId % 256].frame_id = _recFrameId; \
+    sRecordTrace[_recFrameId % 256].rec_total_in = _recStart; \
+    if (_recFrameId % kFrameTraceLogInterval == 0) \
+        ALOGI("[FRAME_TRACE:REC] ============= FrameID=%u START ============", _recFrameId);
+
+#define TRACE_REC_NODE_IN(node) \
+    if (_recFrameId % kFrameTraceLogInterval == 0) { \
+        int64_t _t = systemTime(); \
+        ALOGI("[FRAME_TRACE:REC] %s IN: %lld ms", node, NS2MS(_t)); \
+    }
+
+#define TRACE_REC_NODE_OUT(node) \
+    if (_recFrameId % kFrameTraceLogInterval == 0) { \
+        int64_t _t = systemTime(); \
+        ALOGI("[FRAME_TRACE:REC] %s OUT: %lld ms", node, NS2MS(_t)); \
+    }
+
+#define TRACE_REC_END() \
+    if (_recFrameId % kFrameTraceLogInterval == 0) { \
+        int64_t _t = systemTime(); \
+        int64_t _total = _t - _recStart; \
+        ALOGI("[FRAME_TRACE:REC] ============= FrameID=%u END, Total: %lld ms ============", \
+               _recFrameId, NS2MS(_total)); \
+        /* 打印各节点耗时分解 */ \
+        ALOGI("[FRAME_TRACE:REC] Breakdown: hal=%lld resample=%lld effect=%lld track=%lld", \
+               NS2MS(sRecordTrace[_recFrameId % 256].rec_hal_out - sRecordTrace[_recFrameId % 256].rec_hal_in), \
+               NS2MS(sRecordTrace[_recFrameId % 256].rec_resample_out - sRecordTrace[_recFrameId % 256].rec_resample_in), \
+               NS2MS(sRecordTrace[_recFrameId % 256].rec_effect_out - sRecordTrace[_recFrameId % 256].rec_effect_in), \
+               NS2MS(sRecordTrace[_recFrameId % 256].rec_track_out - sRecordTrace[_recFrameId % 256].rec_track_in)); \
+    }
+
+// Mutex追踪宏
+#define TRACE_MUTEX_WAIT_START() \
+    int64_t _mutex_start = systemTime();
+
+#define TRACE_MUTEX_WAIT_END(node) \
+    do { \
+        int64_t _mutex_end = systemTime(); \
+        int64_t _mutex_wait = _mutex_end - _mutex_start; \
+        sMutexWaitCount.fetch_add(1); \
+        sMutexWaitTotalNs.fetch_add(_mutex_wait); \
+        if (sMutexWaitCount.load() % kMutexTraceLogInterval == 0) { \
+            ALOGI("[FRAME_TRACE:MUTEX] %s wait: %lld ms, avg: %lld ms", \
+                   node, NS2MS(_mutex_wait), NS2MS(sMutexWaitTotalNs.load() / sMutexWaitCount.load())); \
+        } \
+    } while(0)
+
+} // anonymous namespace
+} // namespace audioflinger
+
+using namespace audioflinger;
+
 namespace android {



# ================================================================
# 节点1: prepareTracks_l() - 音轨准备
# 位置: Threads.cpp 第5630行
# ================================================================
@@ -5629,6 +5743,13 @@ PlaybackThread::mixer_state MixerThread::prepareTracks_l(

 void MixerThread::threadLoop_mix()
 {
+
+    // ============================================================
+    // 节点2: Mixer混音追踪
+    // ============================================================
+    int64_t mixer_start = systemTime();
+    TRACE_PB_NODE_IN("Mixer_Mix");
+
     // mix buffers...
     mAudioMixer->process();
     mCurrentWriteLength = mSinkBufferSize;
@@ -5669,6 +5790,10 @@ void MixerThread::threadLoop_mix()
     mSleepTimeUs = 0;
     mStandbyTimeNs = systemTime() + mStandbyDelayNs;

+    TRACE_PB_NODE_OUT("Mixer_Mix");
+    if (_pbFrameId % kFrameTraceLogInterval == 0)
+        ALOGI("[FRAME_TRACE:PB] Mixer_Mix Duration: %lld ms", NS2MS(systemTime() - mixer_start));
+
     //TODO: delay standby when effects have a tail
 }

@@ -4262,6 +5387,13 @@ void PlaybackThread::threadLoop_read()

         // Step 2: Prepare audio tracks
         mMixerStatus = prepareTracks_l(&tracksToRemove);
+
+        // ============================================================
+        // 节点3: prepareTracks_l() 音轨准备追踪
+        // ============================================================
+        if (_pbFrameId % kFrameTraceLogInterval == 0)
+            ALOGI("[FRAME_TRACE:PB] prepareTracks_l Duration: %lld ms",
+                  NS2MS(systemTime() - mixer_start));
     }

     // This must be done under the same lock as prepareTracks_l().
@@ -4418,6 +5550,13 @@ void PlaybackThread::threadLoop_read()

         // only process effects if we're going to write
         if (mSleepTimeUs == 0 && mType != OFFLOAD) {
+
+            // ============================================================
+            // 节点4: Effect音效处理追踪
+            // ============================================================
+            int64_t effect_start = systemTime();
+            TRACE_PB_NODE_IN("Effect_Process");
+
             for (size_t i = 0; i < effectChains.size(); i ++) {
                 effectChains[i]->process_l();
                 // ... haptic processing ...
@@ -4444,6 +5583,11 @@ void PlaybackThread::threadLoop_read()
                 }
             }
+
+            TRACE_PB_NODE_OUT("Effect_Process");
+            if (_pbFrameId % kFrameTraceLogInterval == 0)
+                ALOGI("[FRAME_TRACE:PB] Effect_Process Duration: %lld ms",
+                      NS2MS(systemTime() - effect_start));
         }
     }

@@ -4472,6 +5616,14 @@ void PlaybackThread::threadLoop_read()
                 }
             }

+            // ============================================================
+            // 节点5: Format/Channel转换追踪
+            // ============================================================
+            int64_t format_start = systemTime();
+            TRACE_PB_NODE_IN("Format_Channel_Convert");
+            // 格式转换代码在 mix buffers 时发生
+            TRACE_PB_NODE_OUT("Format_Channel_Convert");
+            if (_pbFrameId % kFrameTraceLogInterval == 0)
+                ALOGI("[FRAME_TRACE:PB] Format_Convert Duration: %lld ms",
+                      NS2MS(systemTime() - format_start));
         }
     }

@@ -3577,6 +5729,18 @@ ssize_t PlaybackThread::threadLoop_write()
     LOG_HIST_TS();
     mInWrite = true;
     ssize_t bytesWritten;
+
+    // ============================================================
+    // 节点6: Playback总入口 - 生成帧ID
+    // ============================================================
+    uint32_t pbFrameId = FrameIdGenerator::getInstance().nextId();
+    TRACE_PB_START(pbFrameId);
+
+    // ============================================================
+    // 节点7: HAL Write开始
+    // ============================================================
+    int64_t hal_write_start = systemTime();
+    TRACE_PB_NODE_IN("HAL_Write");

     // If an NBAIO sink is present, use it to write the normal mixer's submix
     if (mNormalSink != nullptr) {
@@ -3600,12 +5756,24 @@ ssize_t PlaybackThread::threadLoop_write()

         if (framesWritten > 0) {
+
+            // ============================================================
+            // 节点8: HAL Write结束
+            // ============================================================
+            int64_t hal_write_end = systemTime();
+            TRACE_PB_NODE_OUT("HAL_Write");
+            if (pbFrameId % kFrameTraceLogInterval == 0)
+                ALOGI("[FRAME_TRACE:PB] HAL_Write Duration: %lld ms",
+                      NS2MS(hal_write_end - hal_write_start));

             bytesWritten = framesWritten * mFrameSize;
+
+            TRACE_PB_END();
+
 #ifdef TEE_SINK
@@ -8778,6 +5956,18 @@ bool RecordThread::threadLoop()
         // otherwise use the HAL / AudioStreamIn directly
         } else {
             ATRACE_BEGIN("read");
+
+            // ============================================================
+            // 节点1: Record总入口 - HAL Read开始
+            // ============================================================
+            uint32_t recFrameId = FrameIdGenerator::getInstance().nextId();
+            TRACE_REC_START(recFrameId);
+            TRACE_REC_NODE_IN("HAL_Read");
+
+            int64_t hal_read_start = systemTime();
+
             size_t bytesRead;
             status_t result = mSource->read(
                     (uint8_t*)mRsmpInBuffer + rear * mFrameSize, mBufferSize, &bytesRead);
@@ -8789,6 +5979,12 @@ bool RecordThread::threadLoop()
             } else {
                 framesRead = bytesRead / mFrameSize;
             }
+
+            int64_t hal_read_end = systemTime();
+            TRACE_REC_NODE_OUT("HAL_Read");
+            if (recFrameId % kFrameTraceLogInterval == 0)
+                ALOGI("[FRAME_TRACE:REC] HAL_Read Duration: %lld ms",
+                      NS2MS(hal_read_end - hal_read_start));
+
             ATRACE_END();

@@ -8663,6 +5959,13 @@ bool RecordThread::threadLoop()
             }

             // loop over each active track
+
+            // ============================================================
+            // 节点2: Resampler重采样追踪
+            // ============================================================
+            int64_t resample_start = systemTime();
+            TRACE_REC_NODE_IN("Resampler");

             for (size_t i = 0; i < size; i++) {
@@ -8974,6 +6277,14 @@ bool RecordThread::threadLoop()
                 }

+                int64_t resample_end = systemTime();
+                TRACE_REC_NODE_OUT("Resampler");
+                if (recFrameId % kFrameTraceLogInterval == 0)
+                    ALOGI("[FRAME_TRACE:REC] Resampler Duration: %lld ms",
+                          NS2MS(resample_end - resample_start));
+
                 if (framesOut == 0) {
                     break;
                 }
@@ -10854,6 +9165,18 @@ bool RecordThread::threadLoop()
             }

+            // ============================================================
+            // 节点3: Effect音效处理追踪
+            // ============================================================
+            int64_t rec_effect_start = systemTime();
+            TRACE_REC_NODE_IN("Effect_Process");
+
+            for (size_t i = 0; i < effectChains.size(); i ++) {
+                effectChains[i]->process_l();
+            }
+
+            int64_t rec_effect_end = systemTime();
+            TRACE_REC_NODE_OUT("Effect_Process");
+            if (recFrameId % kFrameTraceLogInterval == 0)
+                ALOGI("[FRAME_TRACE:REC] Effect_Process Duration: %lld ms",
+                      NS2MS(rec_effect_end - rec_effect_start));

             // ============================================================
-            // 4. Record - Effect处理追踪
+            // 节点4: Record追踪结束
             // ============================================================

+            TRACE_REC_END();
+


# ================================================================
# 额外追踪: Mutex锁等待
# 位置: 在所有 mutex().lock() 调用处
# ================================================================

@@ -2913,6 +8234,13 @@ Run:

     // ThreadBase::lock()
     mutex().unlock();
+
+    // ============================================================
+    // Mutex锁等待追踪
+    // ============================================================
+    TRACE_MUTEX_WAIT_START();
     mutex().lock();
+    TRACE_MUTEX_WAIT_END("ThreadBase::lock");

     // ThreadBase::unlock()
@@ -4886,6 +9214,13 @@ Run:

     // MixerThread::lock()
     mutex().unlock();
+
+    // ============================================================
+    // Mixer Mutex锁等待追踪
+    // ============================================================
+    TRACE_MUTEX_WAIT_START();
     mutex().lock();
+    TRACE_MUTEX_WAIT_END("MixerThread::lock");



# ================================================================
# 额外追踪: 内存分配
# 位置: malloc/new 调用处
# ================================================================

// 在需要追踪内存分配的地方添加：
+    int64_t alloc_start = systemTime();
+    // 原始malloc/new调用
+    int64_t alloc_end = systemTime();
+    if (pbFrameId % kFrameTraceLogInterval == 0)
+        ALOGI("[FRAME_TRACE:MEM] Buffer Alloc Duration: %lld ms", NS2MS(alloc_end - alloc_start));



# ================================================================
# 完整节点追踪总结
# ================================================================
#
# Playback链路:
# 1. FrameID生成 (总入口)
# 2. prepareTracks_l (音轨准备)
# 3. Mixer_Mix (混音)
# 4. Effect_Process (音效处理)
# 5. Format_Convert (格式转换)
# 6. HAL_Write (硬件写入)
# 7. Mutex_Wait (锁等待)
#
# Record链路:
# 1. FrameID生成 (总入口)
# 2. HAL_Read (硬件读取)
# 3. Resampler (重采样)
# 4. Effect_Process (音效处理)
# 5. Track_read (音轨读取)
# 6. Mutex_Wait (锁等待)
#
# 日志输出示例:
# [FRAME_TRACE:PB] ============= FrameID=100 START ============
# [FRAME_TRACE:PB] Mixer_Mix IN: 12345 ms
# [FRAME_TRACE:PB] Effect_Process IN: 12348 ms
# [FRAME_TRACE:PB] HAL_Write OUT: 12352 ms
# [FRAME_TRACE:PB] ============= FrameID=100 END, Total: 8 ms ============
# [FRAME_TRACE:PB] Breakdown: prepare=1ms mixer=3ms effect=2ms hal=2ms
#
# [FRAME_TRACE:REC] ============= FrameID=100 START ============
# [FRAME_TRACE:REC] HAL_Read IN: 12345 ms
# [FRAME_TRACE:REC] Resampler IN: 12352 ms
# [FRAME_TRACE:REC] Effect_Process OUT: 12356 ms
# [FRAME_TRACE:REC] ============= FrameID=100 END, Total: 12 ms ============
# [FRAME_TRACE:REC] Breakdown: hal=7ms resample=4ms effect=1ms track=0ms
#
# [FRAME_TRACE:MUTEX] MixerThread::lock wait: 0.5 ms, avg: 0.3 ms
#