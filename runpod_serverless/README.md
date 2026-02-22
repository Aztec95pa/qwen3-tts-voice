# RunPod Serverless デプロイ手順

## この構成について

Qwen3-TTS をRunPod Serverless上で動かすための設定ファイルです。

**メリット：**
- リクエストが来た時だけGPUが動く（使った分だけ課金）
- 24時間いつでもリクエスト受付可能
- 使っていない時間は**課金ゼロ**

## ファイル構成

```
runpod_serverless/
├── Dockerfile      # コンテナイメージ定義
├── handler.py      # RunPod Serverless ハンドラ
├── .dockerignore   # ビルド除外ファイル
└── README.md       # このファイル
```

## デプロイ方法

### 方法A: GitHub連携（推奨）

1. このリポジトリをGitHubにプッシュ
2. RunPod Console → Serverless → New Endpoint
3. 「Connect GitHub」でリポジトリを接続
4. Dockerfile のパスを `runpod_serverless/Dockerfile` に設定
5. デプロイ

### 方法B: Docker Hub経由

```bash
# ローカルまたはCI/CDでビルド& プッシュ
docker build -f runpod_serverless/Dockerfile -t YOUR_DOCKERHUB/qwen3-tts-serverless:latest .
docker push YOUR_DOCKERHUB/qwen3-tts-serverless:latest
```

RunPod Console → Serverless → New Endpoint → Import from Docker Registry

## API使用例

### 新規ボイスクローン＆音声生成

```python
import runpod
import base64

runpod.api_key = "YOUR_RUNPOD_API_KEY"
endpoint = runpod.Endpoint("YOUR_ENDPOINT_ID")

# 参照音声を読み込み
with open("reference_voice.wav", "rb") as f:
    ref_audio_b64 = base64.b64encode(f.read()).decode()

result = endpoint.run_sync({
    "input": {
        "ref_audio_base64": ref_audio_b64,
        "text": "こんにちは、これはAIが生成した音声です。",
        "language": "Japanese",
        "save_profile": True,
    }
})

# 生成された音声を保存
audio_bytes = base64.b64decode(result["audio_base64"])
with open("output.wav", "wb") as f:
    f.write(audio_bytes)

print(f"Voice ID (再利用用): {result.get('voice_id')}")
```

### 保存済み声で再生成

```python
result = endpoint.run_sync({
    "input": {
        "voice_id": "保存されたvoice_id",
        "text": "別のテキストを読み上げます。",
        "language": "Japanese",
    }
})
```
