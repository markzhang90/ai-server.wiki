## 基本信息

- 协议版本: 1
- 传输方式: Websocket
- 音频格式: OPUS
- 音频参数:
  - 采样率: 16000Hz 
  - 通道数: 1
  - 帧长: 60ms

## 连接建立

### 1. 客户端连接Websocket服务器时需要携带以下headers:
Authorization: Bearer <access_token>
Protocol-Version: 1
Device-Id: <设备MAC地址>
Client-Id: <设备UUID>

### 2. 连接成功后,客户端发送注册消息:
{
    "type": "register",
    "sdk_version": 1,
    "transport": "websocket",
    "device_params":{
 
    },
    "audio_params": {
        "format": "opus",
        "sample_rate": 16000,
        "channels": 1,
        "frame_duration": 60
    }
}

### 3. 服务端响应hello消息:
{
    "type": "register",
    "response": "success",
    "transport": "websocket",
    "config": {
        "audio_params": {
            "sample_rate": 16000
        },
        "person": {
            "name": "小1"
        },
    }
}

## 消息类型

### 1. 语音识别相关消息
#### 1.1【客户端上报】用户开始上传语音
{
    "session_id": "<会话ID>",
    "type": "listen",
    "state": "start",
    "text": "<唤醒词>"
}
#### 1.2 【客户端上报】用户对话文本内容
{
    "session_id": "<会话ID>",
    "type": "listen",
    "state": "detect",
    "text": "<监听内容>"
}

#### 1.3【客户端上报】用户停止说话
{
    "session_id": "<会话ID>",
    "type": "listen",
    "state": "stop"
}


### 2.  【客户端下发】语音合成相关消息
状态类型:
- "start": 开始播放
- "stop": 停止播放  
- "sentence_start": 新句子开始
#### 2.1 服务端发送的TTS状态消息-本轮对话开始:
{
    "type": "tts",
    "session_id": "<会话ID>",
    "state": "start",
}
#### 2.2 服务端发送的TTS状态消息-本轮对话文本:
{
    "type": "tts",
    "session_id": "<会话ID>",
    "state": "sentence_start",
    "text":"<对话文本>"
}
#### 2.3 服务端发送的TTS状态消息-本轮对话结束:
{
    "type": "tts",
    "session_id": "<会话ID>",
    "state": "stop",
}
### 3. 【客户端上报】中止消息
{
    "session_id": "<会话ID>",
    "type": "abort",
    "reason": "wake_word_detected" // 可选
}

### 4.IoT设备相关消息
#### 4.1【客户端上报】 设备状态
{
    "session_id": "<会话ID>",
    "type": "iot",
    "states": ""
}

### 5. 【服务端下发】 情感状态消息
情感类型 happy/sad
{
    "type": "llm",
    "emotion": "<情感类型>"
}

## 二进制数据传输

- 音频数据使用二进制帧传输
- 客户端asr之后的文本数据/如果需要云端asr需要发送OPUS编码的音频数据
- 服务端返回OPUS编码的TTS音频数据

## 错误处理

当发生网络错误问题时，客户端会收到错误消息并关闭连接。客户端需要实现重连机制。

会话流程
![image](https://github.com/user-attachments/assets/e8264b80-1360-4ecb-8395-b6c4c29e8156)

