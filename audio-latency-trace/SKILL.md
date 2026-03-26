---
name: "audio-latency-trace"
description: "追踪安卓OpenSLES通话过程中音频数据在各节点的耗时。当用户需要分析音频延迟、定位性能瓶颈或优化音频链路时调用。"
---

# OpenSLES音频延迟追踪方案

本技能提供完整的代码埋点方案，用于追踪安卓通话过程中OpenSLES音频数据在各个节点的耗时。

## 核心原理

在音频数据流转的关键节点添加时间戳，记录数据进入和离开每个模块的时间，计算各阶段耗时。

## 音频数据流架构

```
通话录音 → OpenSLES Input → AudioFlinger → HAL → 硬件
                                       ↓
通话放音 ← OpenSLES Output ← AudioFlinger ← HAL ← 硬件
```

## 关键追踪节点

### 节点1：OpenSLES Input（应用层）

**文件位置**：`frameworks/av/media/opensles/` 或 应用层OpenSLES实现

**追踪点**：
- `Enqueue恋恋的手`（数据进入）
- `Dequeue恋恋的手`（数据取出）
- Buffer生命周期

**代码示例**：

```cpp
// 在数据入队时添加
#include <utils/SystemClock.h>

#define AUDIO_TRACE_LOG_TAG 0x12345678

static inline void audio_trace_log(const char* tag, int64_t timestamp) {
    ALOGI("[AUDIO_TRACE] %s: %lld ms", tag, ns2ms(timestamp));
}

// 入队追踪
void OpenSLEngine_EnqueueTrace(SLObjectItf itf, const void *buffer, SLuint32 size) {
    int64_t t1 = systemTime(SYSTEM_TIME_MONOTONIC);
    audio_trace_log("OpenSL_Input_Enqueue_Start", t1);

    // 原始入队操作
    result = (*itf)->Enqueue(itf, buffer, size);

    int64_t t2 = systemTime(SYSTEM_TIME_MONOTONIC);
    audio_trace_log("OpenSL_Input_Enqueue_End", t2);
    audio_trace_log("OpenSL_Input_Enqueue_Duration", t2 - t1);
}

// 出队追踪
void OpenSLEngine_DequeueTrace(SLObjectItf itf, void *buffer, SLuint32 size) {
    int64_t t1 = systemTime(SYSTEM_TIME_MONOTONIC);
    audio_trace_log("OpenSL_Input_Dequeue_Start", t1);

    // 原始出队操作
    result = (*itf)->Dequeue(itf, buffer, size);

    int64_t t2 = systemTime(SYSTEM_TIME_MONOTONIC);
    audio_trace_log("OpenSL_Input_Dequeue_End", t2);
    audio_trace_log("OpenSL_Input_Dequeue_Duration", t2 - t1);
}
```

---

### 节点2：AudioFlinger（服务层）

**文件位置**：`frameworks/av/services/audioflinger/`

**追踪点**：
- `AudioFlinger::RecordThread::read`（读取数据）
- `AudioFlinger::PlaybackThread::write`（写入数据）
- `AudioBufferProvider::getBuffer`（获取buffer）

**代码示例**：

```cpp
// frameworks/av/services/audioflinger/ThreadBase.h
// 添加追踪成员变量
class ThreadBase {
private:
    struct AudioTrace {
        int64_t mLastReadTime;
        int64_t mLastWriteTime;
        int64_t mTotalReadDuration;
        int64_t mTotalWriteDuration;
        int mReadCount;
        int mWriteCount;
    };
    AudioTrace mAudioTrace;
};

// frameworks/av/services/audioflinger/AudioFlinger.cpp
// 在read函数中添加

ssize_t AudioFlinger::RecordThread::readTrace(
        AudioBufferProvider::Buffer* buffer, size_t frames) {
    int64_t t1 = systemTime(SYSTEM_TIME_MONOTONIC);
    audio_trace_log("AF_Record_read_Start", t1);

    ssize_t result = read(buffer, frames);

    int64_t t2 = systemTime(SYSTEM_TIME_MONOTONIC);
    int64_t duration = t2 - t1;

    audio_trace_log("AF_Record_read_End", t2);
    audio_trace_log("AF_Record_read_Duration", duration);

    // 更新统计
    mAudioTrace.mTotalReadDuration += duration;
    mAudioTrace.mReadCount++;
    mAudioTrace.mLastReadTime = t2;

    // 每100帧输出一次统计
    if (mAudioTrace.mReadCount % 100 == 0) {
        ALOGI("[AUDIO_TRACE] AF_Record Avg read time: %lld ms, Count: %d",
              ns2ms(mAudioTrace.mTotalReadDuration / mAudioTrace.mReadCount),
              mAudioTrace.mReadCount);
    }

    return result;
}
```

---

### 节点3：Audio HAL（硬件抽象层）

**文件位置**：`hardware/interfaces/audio/core/` 或 厂商实现

**追踪点**：
- `stream_in::read`（读取数据）
- `stream_out::write`（写入数据）
- `device_open`/`device_close`（设备开关）

**代码示例**：

```cpp
// hardware/interfaces/audio/core/1.0/StreamImpl.cpp

// Input Stream Read追踪
Return<void> StreamIn::readTrace() {
    int64_t t1 = systemTime(SYSTEM_TIME_MONOTONIC);
    ALOGI("[AUDIO_TRACE] HAL_Input_read_Start: %lld ms", ns2ms(t1));

    auto result = read();

    int64_t t2 = systemTime(SYSTEM_TIME_MONOTONIC);
    ALOGI("[AUDIO_TRACE] HAL_Input_read_End: %lld ms", ns2ms(t2));
    ALOGI("[AUDIO_TRACE] HAL_Input_read_Duration: %lld ms", ns2ms(t2 - t1));

    return result;
}

// Output Stream Write追踪
Return<void> StreamOut::writeTrace() {
    int64_t t1 = systemTime(SYSTEM_TIME_MONOTONIC);
    ALOGI("[AUDIO_TRACE] HAL_Output_write_Start: %lld ms", ns2ms(t1));

    auto result = write();

    int64_t t2 = systemTime(SYSTEM_TIME_MONOTONIC);
    ALOGI("[AUDIO_TRACE] HAL_Output_write_End: %lld ms", ns2ms(t2));
    ALOGI("[AUDIO_TRACE] HAL_Output_write_Duration: %lld ms", ns2ms(t2 - t1));

    return result;
}
```

---

### 节点4：Audio Policy（策略层）

**文件位置**：`frameworks/av/services/audiopolicy/`

**追踪点**：
- 路由决策时间
- 设备切换时间

---

## 完整追踪宏定义

创建统一的头文件来管理所有追踪点：

```cpp
// audio_trace.h
#ifndef AUDIO_TRACE_H
#define AUDIO_TRACE_H

#include <android/log.h>
#include <utils/SystemClock.h>

#define ATRACE_TAG_AUDIO 0x12345678

#define AUDIO_TRACE_LOG_TAG "[AUDIO_TRACE]"

// 时间转换宏
#define ns2ms(ns) ((ns) / 1000000LL)
#define ns2us(ns) ((ns) / 1000LL)

// 追踪日志开关
#ifdef AUDIO_TRACE_ENABLED
    #define AUDIO_TRACE_LOGI(tag, fmt, ...) \
        __android_log_print(ANDROID_LOG_INFO, AUDIO_TRACE_LOG_TAG, \
            "[%s] " fmt, tag, ##__VA_ARGS__)
    #define AUDIO_TRACE_LOGD(tag, fmt, ...) \
        __android_log_print(ANDROID_LOG_DEBUG, AUDIO_TRACE_LOG_TAG, \
            "[%s] " fmt, tag, ##__VA_ARGS__)
#else
    #define AUDIO_TRACE_LOGI(tag, fmt, ...)
    #define AUDIO_TRACE_LOGD(tag, fmt, ...)
#endif

// 节点追踪结构
struct AudioNodeTrace {
    const char* node_name;
    int64_t enter_time;
    int64_t exit_time;
    int64_t total_duration;
    int32_t call_count;

    void enter(const char* tag) {
        enter_time = systemTime(SYSTEM_TIME_MONOTONIC);
        AUDIO_TRACE_LOGI(tag, "ENTER %s", node_name);
    }

    void exit(const char* tag) {
        exit_time = systemTime(SYSTEM_TIME_MONOTONIC);
        total_duration += (exit_time - enter_time);
        call_count++;
        AUDIO_TRACE_LOGI(tag, "EXIT %s, Duration: %lld ms",
            node_name, ns2ms(exit_time - enter_time));
    }

    void print_summary() {
        if (call_count > 0) {
            AUDIO_TRACE_LOGI(node_name,
                "Summary - Avg: %lld ms, Total: %lld ms, Count: %d",
                ns2ms(total_duration / call_count),
                ns2ms(total_duration),
                call_count);
        }
    }
};

// 自动计时器类（RAII）
class AudioAutoTimer {
public:
    AudioAutoTimer(const char* node_name, const char* tag)
        : mNodeName(node_name), mTag(tag) {
        mStartTime = systemTime(SYSTEM_TIME_MONOTONIC);
        AUDIO_TRACE_LOGI(mTag, "START %s", mNodeName);
    }

    ~AudioAutoTimer() {
        int64_t endTime = systemTime(SYSTEM_TIME_MONOTONIC);
        int64_t duration = endTime - mStartTime;
        AUDIO_TRACE_LOGI(mTag, "END %s, Duration: %lld ms",
            mNodeName, ns2ms(duration));
    }

private:
    const char* mNodeName;
    const char* mTag;
    int64_t mStartTime;
};

// 使用示例
#define AUDIO_TRACE_FUNC(node_name) \
    AudioAutoTimer _timer_(node_name, __FUNCTION__)

#endif // AUDIO_TRACE_H
```

---

## 编译配置

### 开启追踪日志

```makefile
# 在 BoardConfig.mk 或 audio.mk 中添加
AUDIO_TRACE_ENABLED := true

# 或者在源码中定义
#define AUDIO_TRACE_ENABLED 1
```

### 编译命令

```bash
# 编译整个项目
source build/envsetup.sh
lunch <your_target>
m -j$(nproc)

# 只编译audioflinger
m -j$(nproc) audioflinger

# 编译HAL
m -j$(nproc) audio.primary.<hardware>
```

---

## 日志分析

### 开启完整日志

```bash
# 开启所有音频日志
adb shell "setprop log.tag.AudioTrace VERBOSE"
adb shell "setprop log.tag.AudioFlinger VERBOSE"

# 开启audioflinger日志
adb shell "setprop log.tag.AudioFlinger DEBUG"

# 查看日志
adb logcat | grep "\[AUDIO_TRACE\]"
```

### 日志分析脚本

```python
#!/usr/bin/env python3
# audio_latency_analyzer.py

import re
import sys
from collections import defaultdict

class AudioLatencyAnalyzer:
    def __init__(self):
        self.nodes = defaultdict(list)
        self.flows = []

    def parse_log(self, log_file):
        pattern = re.compile(
            r'\[AUDIO_TRACE\] (\w+): (ENTER|EXIT|START|END|Duration): (\w+), Duration: (\d+) ms'
        )

        with open(log_file, 'r') as f:
            for line in f:
                match = pattern.search(line)
                if match:
                    tag, action, node, duration = match.groups()
                    self.nodes[node].append({
                        'action': action,
                        'duration': int(duration),
                        'line': line.strip()
                    })

    def calculate_stats(self):
        print("\n" + "="*60)
        print("音频延迟分析报告")
        print("="*60)

        for node, entries in self.nodes.items():
            durations = [e['duration'] for e in entries]
            avg = sum(durations) / len(durations) if durations else 0
            max_d = max(durations) if durations else 0
            min_d = min(durations) if durations else 0

            print(f"\n节点: {node}")
            print(f"  调用次数: {len(entries)}")
            print(f"  平均延迟: {avg:.2f} ms")
            print(f"  最大延迟: {max_d} ms")
            print(f"  最小延迟: {min_d} ms")

    def print_detailed_logs(self):
        print("\n" + "="*60)
        print("详细日志")
        print("="*60)

        for node, entries in self.nodes.items():
            print(f"\n>>> {node} <<<")
            for entry in entries[-10:]:  # 最近10条
                print(f"  {entry['action']}: {entry['duration']} ms")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("用法: python audio_latency_analyzer.py <log_file>")
        sys.exit(1)

    analyzer = AudioLatencyAnalyzer()
    analyzer.parse_log(sys.argv[1])
    analyzer.calculate_stats()
    analyzer.print_detailed_logs()
```

### 使用方法

```bash
# 1. 抓取日志
adb logcat | grep "\[AUDIO_TRACE\]" > audio_trace.log

# 2. 运行通话测试
# ...

# 3. 分析日志
python audio_latency_analyzer.py audio_trace.log
```

---

## 关键节点耗时分析表

| 节点 | 正常耗时 | 异常耗时 | 可能原因 |
|------|----------|----------|----------|
| OpenSL Enqueue | <1ms | >5ms | 队列满/阻塞 |
| OpenSL Dequeue | <1ms | >5ms | 等待数据 |
| AF Record Read | 3-5ms | >10ms | 线程调度/Buffer不足 |
| AF Playback Write | 3-5ms | >10ms | 线程调度/Buffer不足 |
| HAL Read | 5-10ms | >20ms | 硬件/DSP处理 |
| HAL Write | 5-10ms | >20ms | 硬件/DSP处理 |

---

## 优化建议

### 1. OpenSLES层优化
- 使用双Buffer机制减少等待
- 调整Buffer大小
- 使用同步回调减少轮询

### 2. AudioFlinger层优化
- 调整read/write线程优先级
- 优化BufferQueue大小
- 使用DirectOutput模式绕过Flinger

### 3. HAL层优化
- 使用更快的音频DSP
- 优化驱动代码
- 调整硬件Buffer深度

---

## 完整修改文件清单

| 文件 | 修改内容 |
|------|----------|
| `audio_trace.h` | 新建，统一追踪头文件 |
| `Stream.java` | 应用层追踪点 |
| `AudioRecord.java` | 应用层追踪点 |
| `AudioFlinger.cpp` | 服务层追踪点 |
| `RecordThread.cpp` | 录音线程追踪 |
| `PlaybackThread.cpp` | 放音线程追踪 |
| `AudioHAL.cpp` | 硬件抽象层追踪 |
| `StreamIn.cpp` | 输入流追踪 |
| `StreamOut.cpp` | 输出流追踪 |

---

## 注意事项

1. **性能影响**：追踪日志会影响性能，调试完成后移除
2. **日志量**：通话场景下日志量很大，使用日志级别控制
3. **时间精度**：使用`SYSTEM_TIME_MONOTONIC`保证时间单调性
4. **多线程**：注意线程安全，使用原子操作统计

---

## 下一步

1. 在本地创建 `audio_trace.h` 头文件
2. 选择要追踪的节点开始添加代码
3. 编译并刷入设备
4. 运行测试并抓取日志
5. 使用分析脚本生成报告

---

# 单帧追踪方案（进阶）

## 核心思路

给每一帧音频数据加唯一ID，在每个节点记录该帧的到达时间和处理耗时，从而追踪**完整生命周期**。

## 帧数据结构

```cpp
// 每一帧的追踪信息
struct AudioFrameTrace {
    uint32_t frame_id;        // 帧唯一ID（递增）
    uint32_t timestamp;       // 帧时间戳（音频采样时间）
    int64_t create_time;      // 创建时间（systemTime）
    int64_t openl_in_time;    // 进入OpenSL时间
    int64_t openl_out_time;   // 离开OpenSL时间
    int64_t af_in_time;       // 进入AudioFlinger时间
    int64_t af_out_time;      // 离开AudioFlinger时间
    int64_t hal_in_time;      // 进入HAL时间
    int64_t hal_out_time;     // 离开HAL时间
    int32_t frame_size;       // 帧大小
    uint8_t node_flags;       // 经过的节点标记
};

// 帧ID生成器（原子操作保证线程安全）
class FrameIdGenerator {
public:
    static FrameIdGenerator& getInstance() {
        static FrameIdGenerator instance;
        return instance;
    }

    uint32_t nextId() {
        return atomic_fetch_add(&mCounter, 1);
    }

private:
    FrameIdGenerator() : mCounter(0) {}
    std::atomic<uint32_t> mCounter;
};

// 节点标记定义
enum AudioNodeMask {
    NODE_OPENSL_INPUT  = 1 << 0,
    NODE_OPENSL_OUTPUT = 1 << 1,
    NODE_AF_INPUT     = 1 << 2,
    NODE_AF_OUTPUT    = 1 << 3,
    NODE_HAL_INPUT    = 1 << 4,
    NODE_HAL_OUTPUT   = 1 << 5,
};
```

## 单帧追踪实现

### 1. OpenSLES Input节点

```cpp
// OpenSLES Input入队时
void OpenSL_Input_Enqueue(SLObjectItf itf, const void *buffer, SLuint32 size) {
    // 获取或创建帧追踪信息
    AudioFrameTrace* trace = GetOrCreateFrameTrace(buffer);

    trace->frame_id = FrameIdGenerator::getInstance().nextId();
    trace->openl_in_time = systemTime(SYSTEM_TIME_MONOTONIC);
    trace->node_flags |= NODE_OPENSL_INPUT;

    // 原始入队操作
    (*itf)->Enqueue(itf, buffer, size);

    trace->openl_out_time = systemTime(SYSTEM_TIME_MONOTONIC);

    // 打印单帧追踪（每100帧打印一次避免日志爆炸）
    if (trace->frame_id % 100 == 0) {
        ALOGI("[FRAME_TRACE] FrameID=%u OpenSL_In=%lld Out=%lld Dur=%lldms",
            trace->frame_id,
            ns2ms(trace->openl_in_time),
            ns2ms(trace->openl_out_time),
            ns2ms(trace->openl_out_time - trace->openl_in_time));
    }
}

// 从buffer获取追踪信息的key（可以用buffer地址）
static inline AudioFrameTrace* GetOrCreateFrameTrace(const void* buffer) {
    // 简单实现：使用静态map存储
    static std::unordered_map<uint64_t, AudioFrameTrace> sTraceMap;
    uint64_t key = reinterpret_cast<uint64_t>(buffer);
    return &sTraceMap[key];
}
```

### 2. AudioFlinger Record节点

```cpp
// AudioFlinger RecordThread中
ssize_t RecordThread::readTrace(AudioBufferProvider::Buffer* buffer) {
    AudioFrameTrace* trace = GetOrCreateFrameTrace(buffer->raw);

    trace->af_in_time = systemTime(SYSTEM_TIME_MONOTONIC);
    trace->node_flags |= NODE_AF_INPUT;

    ssize_t result = read(buffer);

    trace->af_out_time = systemTime(SYSTEM_TIME_MONOTONIC);

    // 计算总延迟（从OpenSL到AudioFlinger）
    int64_t total_latency = trace->af_out_time - trace->openl_in_time;

    if (trace->frame_id % 100 == 0) {
        ALOGI("[FRAME_TRACE] FrameID=%u AF_In=%lld Out=%lld Dur=%lldms TotalLatency=%lldms",
            trace->frame_id,
            ns2ms(trace->af_in_time),
            ns2ms(trace->af_out_time),
            ns2ms(trace->af_out_time - trace->af_in_time),
            ns2ms(total_latency));
    }

    return result;
}
```

### 3. HAL Input节点

```cpp
// Audio HAL StreamIn
Return<void> StreamIn::readTrace() {
    AudioFrameTrace* trace = GetOrCreateFrameTrace(buffer);

    trace->hal_in_time = systemTime(SYSTEM_TIME_MONOTONIC);
    trace->node_flags |= NODE_HAL_INPUT;

    auto result = read(buffer);

    trace->hal_out_time = systemTime(SYSTEM_TIME_MONOTONIC);

    // 计算完整链路延迟
    int64_t total_latency = trace->hal_out_time - trace->openl_in_time;

    // 计算每个节点的耗时
    int64_t openl_dur = trace->openl_out_time - trace->openl_in_time;
    int64_t af_dur = trace->af_out_time - trace->af_in_time;
    int64_t hal_dur = trace->hal_out_time - trace->hal_in_time;

    if (trace->frame_id % 100 == 0) {
        ALOGI("[FRAME_TRACE] FrameID=%u TotalLatency=%lldms "
              "(OpenSL:%lld + AF:%lld + HAL:%lld)",
            trace->frame_id, ns2ms(total_latency),
            ns2ms(openl_dur), ns2ms(af_dur), ns2ms(hal_dur));
    }

    return result;
}
```

## 单帧完整日志示例

```
[FRAME_TRACE] FrameID=1001 OpenSL_In=1234567890123 Out=1234567890130 Dur=7ms
[FRAME_TRACE] FrameID=1001 AF_In=1234567890140 Out=1234567890150 Dur=10ms TotalLatency=27ms
[FRAME_TRACE] FrameID=1001 HAL_In=1234567890155 Out=1234567890185 Dur=30ms TotalLatency=62ms
```

解读：
- FrameID=1001 这一帧
- OpenSL处理：7ms
- AudioFlinger处理：10ms
- HAL处理：30ms
- **端到端总延迟：62ms**

## 日志分析脚本（增强版）

```python
#!/usr/bin/env python3
# frame_latency_analyzer.py

import re
from collections import defaultdict

class FrameLatencyAnalyzer:
    def __init__(self):
        self.frames = {}
        self.node_stats = defaultdict(list)

    def parse_log(self, log_file):
        # 解析各节点的追踪日志
        patterns = {
            'openl': re.compile(r'FrameID=(\d+) OpenSL_In=(\d+) Out=(\d+) Dur=(\d+)'),
            'af': re.compile(r'FrameID=(\d+) AF_In=(\d+) Out=(\d+) Dur=(\d+) TotalLatency=(\d+)'),
            'hal': re.compile(r'FrameID=(\d+) HAL_In=(\d+) Out=(\d+) Dur=(\d+) TotalLatency=(\d+)'),
        }

        with open(log_file, 'r') as f:
            for line in f:
                for node, pattern in patterns.items():
                    match = pattern.search(line)
                    if match:
                        self.process_match(node, match)

    def process_match(self, node, match):
        frame_id = int(match.group(1))

        if frame_id not in self.frames:
            self.frames[frame_id] = {'id': frame_id}

        if node == 'openl':
            self.frames[frame_id]['openl_in'] = int(match.group(2))
            self.frames[frame_id]['openl_out'] = int(match.group(3))
            self.frames[frame_id]['openl_dur'] = int(match.group(4))
        elif node == 'af':
            self.frames[frame_id]['af_in'] = int(match.group(2))
            self.frames[frame_id]['af_out'] = int(match.group(3))
            self.frames[frame_id]['af_dur'] = int(match.group(4))
            self.frames[frame_id]['total_latency'] = int(match.group(5))
        elif node == 'hal':
            self.frames[frame_id]['hal_in'] = int(match.group(2))
            self.frames[frame_id]['hal_out'] = int(match.group(3))
            self.frames[frame_id]['hal_dur'] = int(match.group(4))

    def print_report(self):
        print("\n" + "="*80)
        print("单帧追踪分析报告")
        print("="*80)

        # 按总延迟排序
        sorted_frames = sorted(
            [f for f in self.frames.values() if 'total_latency' in f],
            key=lambda x: x['total_latency']
        )

        print(f"\n总帧数: {len(sorted_frames)}")

        if sorted_frames:
            # 统计信息
            latencies = [f['total_latency'] for f in sorted_frames]
            print(f"端到端延迟: 平均={sum(latencies)/len(latencies)/1000:.2f}ms "
                  f"最小={min(latencies)/1000:.2f}ms 最大={max(latencies)/1000:.2f}ms")

            # 节点耗时统计
            openl_durs = [f.get('openl_dur', 0) for f in sorted_frames]
            af_durs = [f.get('af_dur', 0) for f in sorted_frames]
            hal_durs = [f.get('hal_dur', 0) for f in sorted_frames]

            print(f"\n节点耗时分解:")
            print(f"  OpenSL: 平均={sum(openl_durs)/len(openl_durs)/1000:.2f}ms")
            print(f"  AudioFlinger: 平均={sum(af_durs)/len(af_durs)/1000:.2f}ms")
            print(f"  HAL: 平均={sum(hal_durs)/len(hal_durs)/1000:.2f}ms")

            # 延迟最大的10帧
            print(f"\n延迟最大的10帧:")
            print("-" * 80)
            for frame in sorted_frames[-10:]:
                print(f"FrameID={frame['id']}: "
                      f"Total={frame['total_latency']/1000:.2f}ms "
                      f"(OpenSL={frame.get('openl_dur',0)/1000:.2f}ms + "
                      f"AF={frame.get('af_dur',0)/1000:.2f}ms + "
                      f"HAL={frame.get('hal_dur',0)/1000:.2f}ms)")

if __name__ == "__main__":
    import sys
    if len(sys.argv) < 2:
        print("用法: python frame_latency_analyzer.py <log_file>")
        sys.exit(1)

    analyzer = FrameLatencyAnalyzer()
    analyzer.parse_log(sys.argv[1])
    analyzer.print_report()
```

## 使用方法

```bash
# 1. 抓取帧追踪日志
adb logcat | grep "\[FRAME_TRACE\]" > frame_trace.log

# 2. 运行通话测试
# ...

# 3. 分析单帧延迟
python frame_latency_analyzer.py frame_trace.log
```

## 输出报告示例

```
================================================================================
单帧追踪分析报告
================================================================================

总帧数: 1000

端到端延迟: 平均=45.23ms 最小=32.10ms 最大=128.50ms

节点耗时分解:
  OpenSL: 平均=5.12ms
  AudioFlinger: 平均=15.30ms
  HAL: 平均=24.81ms

延迟最大的10帧:
--------------------------------------------------------------------------------
FrameID=4523: Total=128.50ms (OpenSL=5.23ms + AF=45.12ms + HAL=78.15ms)
FrameID=3891: Total=115.23ms (OpenSL=4.89ms + AF=52.34ms + HAL=58.00ms)
FrameID=4127: Total=108.45ms (OpenSL=6.12ms + AF=38.90ms + HAL=63.43ms)
```

---

## 关键：帧ID如何传递

### 方案1：Buffer地址关联（简单）
```cpp
// 使用buffer地址作为key存储追踪信息
// 缺点：buffer复用时需要清理
```

### 方案2：音频时间戳关联（推荐）
```cpp
// 使用音频数据的timestamp作为帧ID
// 在AudioBufferProvider中嵌入追踪信息
struct AudioBufferProvider::Buffer {
    void*       raw;           // buffer指针
    size_t      frameCount;    // 帧数
    size_t      channelCount;   // 声道数
    uint64_t    timestamp;     // 音频时间戳（可作为帧ID）
    AudioFrameTrace* trace;    // 追踪信息指针
};
```

### 方案3：独立帧号（最准）
```cpp
// 在数据流起始处（OpenSL Input）生成递增帧号
// 将帧号编码到音频数据的特殊位置
// 在后续节点解码获取帧号
```

---

## AudioFlinger完整追踪节点（Playback）

| 节点 | 文件 | 函数 | 说明 |
|------|------|------|------|
| Mixer混音 | Threads.cpp | `threadLoop_mix()` | 多轨混音成一路 |
| FastMixer | Threads.cpp | `FastMixer::threadLoop()` | 快速混音线程 |
| Effect处理 | Threads.cpp | `process_effects()` | 音效处理链 |
| Track写 | Tracks.cpp | `Track::write()` | 单轨写入 |
| HAL Write | Threads.cpp | `threadLoop_write()` | 硬件写入 |

## AudioFlinger完整追踪节点（Record）

| 节点 | 文件 | 函数 | 说明 |
|------|------|------|------|
| HAL Read | Threads.cpp | `threadLoop_read()` | 硬件读取 |
| FastCapture | Threads.cpp | `FastCapture::threadLoop()` | 快速捕获线程 |
| Effect处理 | Threads.cpp | `process_effects()` | 音效处理链 |
| Resampler | Threads.cpp | `Resampler*` | 重采样 |
| Track读 | RecordTracks.cpp | `RecordTrack::read()` | 单轨读取 |

---

## 完整节点追踪Diff

### Threads.cpp 完整修改

```cpp
// ========== 文件开头添加 ==========
namespace android {
namespace audioflinger {
namespace {

static constexpr bool kAudioFrameTraceEnabled = true;
static constexpr int kFrameTraceLogInterval = 100; // 每100帧打印一次

class FrameIdGenerator {
public:
    static FrameIdGenerator& getInstance() {
        static FrameIdGenerator instance;
        return instance;
    }
    uint32_t nextId() { return atomic_fetch_add(&mCounter, 1); }
private:
    FrameIdGenerator() : mCounter(0) {}
    std::atomic<uint32_t> mCounter;
};

#define NS2MS(ns) ((ns) / 1000000LL)

struct FrameNodeTrace {
    int64_t app_in, app_out;      // 应用层
    int64_t track_in, track_out;   // 音轨
    int64_t mixer_in, mixer_out;   // 混音器
    int64_t effect_in, effect_out; // 音效
    int64_t fastmixer_in, fastmixer_out; // FastMixer
    int64_t hal_in, hal_out;       // HAL
    uint32_t frame_count;
};

static FrameNodeTrace sPlaybackTrace[256];
static FrameNodeTrace sRecordTrace[256];
static std::mutex sTraceMutex;

// Playback追踪宏
#define TRACE_PB_START(frameId) \
    uint32_t _frameId = frameId; \
    int64_t _trace_start = systemTime(); \
    if (_frameId % kFrameTraceLogInterval == 0) \
        ALOGI("[FRAME_TRACE:PB] FrameID=%u START", _frameId);

#define TRACE_PB_NODE(node, timeVar) \
    timeVar = systemTime(); \
    if (_frameId % kFrameTraceLogInterval == 0) \
        ALOGI("[FRAME_TRACE:PB] %s IN: %lld ms", node, NS2MS(timeVar));

#define TRACE_PB_NODE_OUT(node, timeVar) \
    timeVar = systemTime(); \
    if (_frameId % kFrameTraceLogInterval == 0) { \
        int64_t _dur = timeVar - _trace_start; \
        ALOGI("[FRAME_TRACE:PB] %s OUT: %lld ms, Total: %lld ms", \
              node, NS2MS(timeVar), NS2MS(_dur)); \
    }

// Record追踪宏
#define TRACE_REC_START(frameId) \
    uint32_t _frameId = frameId; \
    int64_t _trace_start = systemTime(); \
    if (_frameId % kFrameTraceLogInterval == 0) \
        ALOGI("[FRAME_TRACE:REC] FrameID=%u START", _frameId);

#define TRACE_REC_NODE(node, timeVar) \
    timeVar = systemTime(); \
    if (_frameId % kFrameTraceLogInterval == 0) \
        ALOGI("[FRAME_TRACE:REC] %s IN: %lld ms", node, NS2MS(timeVar));

#define TRACE_REC_NODE_OUT(node, timeVar) \
    timeVar = systemTime(); \
    if (_frameId % kFrameTraceLogInterval == 0) { \
        int64_t _dur = timeVar - _trace_start; \
        ALOGI("[FRAME_TRACE:REC] %s OUT: %lld ms, Total: %lld ms", \
              node, NS2MS(timeVar), NS2MS(_dur)); \
    }

} // anonymous namespace
} // namespace audioflinger
} // namespace android
using namespace android::audioflinger;

// ========== Playback混音追踪（threadLoop_mix）==========
// 在 threadLoop_mix() 函数开始处添加：
{
    uint32_t frameId = FrameIdGenerator::getInstance().nextId();
    int64_t mixer_start = systemTime();

    // 混音处理代码...

    int64_t mixer_end = systemTime();
    if (frameId % 100 == 0) {
        ALOGI("[FRAME_TRACE:PB] Mixer Duration: %lld ms", NS2MS(mixer_end - mixer_start));
    }
}

// ========== Playback音效追踪（process_effects）==========
// 在 process_effects() 函数中添加：
{
    int64_t effect_start = systemTime();
    // 音效处理代码...
    int64_t effect_end = systemTime();
    if (frameId % 100 == 0) {
        ALOGI("[FRAME_TRACE:PB] Effect Duration: %lld ms", NS2MS(effect_end - effect_start));
    }
}

// ========== Playback HAL Write追踪 ==========
// 在 threadLoop_write() 中（第3600行附近）：
{
    uint32_t frameId = FrameIdGenerator::getInstance().nextId();
    int64_t hal_write_start = systemTime();
    // mNormalSink->write() 调用
    int64_t hal_write_end = systemTime();
    if (frameId % 100 == 0) {
        ALOGI("[FRAME_TRACE:PB] HAL Write Duration: %lld ms", 
              NS2MS(hal_write_end - hal_write_start));
    }
}

// ========== Record HAL Read追踪 ==========
// 在 threadLoop_read() 中（第8787行附近）：
{
    uint32_t frameId = FrameIdGenerator::getInstance().nextId();
    int64_t hal_read_start = systemTime();
    // mSource->read() 调用
    int64_t hal_read_end = systemTime();
    if (frameId % 100 == 0) {
        ALOGI("[FRAME_TRACE:REC] HAL Read Duration: %lld ms",
              NS2MS(hal_read_end - hal_read_start));
    }
}

// ========== Record音效追踪 ==========
// 在音效处理代码中添加：
{
    int64_t effect_start = systemTime();
    // 音效处理代码...
    int64_t effect_end = systemTime();
    if (frameId % 100 == 0) {
        ALOGI("[FRAME_TRACE:REC] Effect Duration: %lld ms",
              NS2MS(effect_end - effect_start));
    }
}

// ========== Record重采样追踪 ==========
// 在Resampler处理代码中添加：
{
    int64_t resample_start = systemTime();
    // 重采样处理...
    int64_t resample_end = systemTime();
    if (frameId % 100 == 0) {
        ALOGI("[FRAME_TRACE:REC] Resampler Duration: %lld ms",
              NS2MS(resample_end - resample_start));
    }
}
```

---

## 完整节点追踪Diff

详细diff已保存到：[COMPLETE_DIFF.md](file:///c:/Users/Administrator/Documents/trae_projects/.trae/skills/audio-latency-trace/COMPLETE_DIFF.md)

### 完整覆盖节点

| Playback链路 | | Record链路 | |
|--------------|--|------------|--|
| FrameID生成 | 总入口 | FrameID生成 | 总入口 |
| prepareTracks_l | 音轨准备 | HAL_Read | 硬件读取 |
| Mixer_Mix | 混音 | Resampler | 重采样 |
| Effect_Process | 音效处理 | Effect_Process | 音效处理 |
| Format_Convert | 格式转换 | Track_read | 音轨读取 |
| HAL_Write | 硬件写入 | Mutex_Wait | 锁等待 |
| Mutex_Wait | 锁等待 | | |

### 额外追踪

| 追踪项 | 说明 |
|--------|------|
| Mutex锁 | 锁竞争等待时间 |
| 内存分配 | Buffer malloc/new |
| 线程调度 | 可用systrace |

---

## 注意事项

1. **日志量**：每帧都打日志量很大，**每100帧或异常时打印**
2. **内存**：帧追踪信息用map存储，**需要定期清理**
3. **性能**：追踪代码本身会引入开销，**调试完要移除**
4. **线程安全**：多线程下使用原子操作