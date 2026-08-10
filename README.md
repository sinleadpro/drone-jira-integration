# drone-jira

A plugin to attach build and deployment details to a Jira issue. For information on how to use the plugin with drone there is a video [here](https://youtu.be/YIKbLeY1-gI)

## Building (CYBERBIZ fork — 請優先使用這個方式)

> 本 repo 是 fork 自官方 [drone/drone-jira](https://github.com/drone/drone-jira)。
> CYBERBIZ 的 Jenkins 同時有 amd64 與 arm64 agent，因此**請一律建置 multi-arch image**，
> 否則 arm64 agent 上 `docker.image('...').inside()` 會直接失敗（exec format error）。
> 下面這個路徑取代官方的 `scripts/build.sh` + `docker/Dockerfile` 兩步驟流程。

一次產出 linux/amd64 + linux/arm64 的 manifest list 並推上自家 ECR：

```shell
# ap-northeast-1
region=string
# 123412341234
account=int
# cyberbiz-20260810
tag=string

# 取得 ECR 的暫時性登入密碼（有效 12 小時），直接餵給 docker login，
# 避免密碼留在 shell history 或檔案裡。
aws ecr get-login-password --region ${region} \
  | docker login --username AWS --password-stdin ${account}.dkr.ecr.${region}.amazonaws.com

docker buildx build --platform linux/amd64,linux/arm64 \
  -f docker/Dockerfile.multiarch \
  -t ${account}.dkr.ecr.${region}.amazonaws.com/drone-jira-integration:${tag} \
  --push .
```

注意事項：

- 前置作業：ECR repository 要先存在
  `aws ecr create-repository --repository-name drone-jira-integration --region ${region}`；
  buildx builder 也必須支援多平台——Docker Desktop 若已啟用 containerd image store 則預設
  builder 即可，否則要先 `docker buildx create --name multiarch --driver docker-container --use`。
- 建議一律用 `--push`。傳統 docker image store 不支援把 manifest list `--load` 進本機 daemon
  （啟用 containerd image store 後才可以）。只想確認能不能 build、不想推上去，
  用 `--output type=cacheonly` 最保險。
- 不需要事先跑 `scripts/build.sh`，也不需要 QEMU／binfmt：`docker/Dockerfile.multiarch` 的 builder stage 釘在 `$BUILDPLATFORM`，由 Go 自行 cross-compile。
- 產出的 image 內容與官方 `docker/Dockerfile` 等價（同樣的 `alpine:3.6` base、同樣來自
  alpine 3.6 的 ca-certificates、同樣的 `CGO_ENABLED=0` 交叉編譯、同樣的 ENTRYPOINT）。
- 驗證兩個架構都在：`docker manifest inspect <image>:<tag>`。
- 官方的 `docker/Dockerfile`、`docker/Dockerfile.linux.arm64`、`.drone.yml` 一律保持不動，以降低日後 rebase 上游的衝突；下面「Building」一節為官方原文，僅供參考。

## Building

Build the plugin binary:

```text
scripts/build.sh
```

Build the plugin image:

```text
docker build -t plugins/jira -f docker/Dockerfile .
```

## Testing

Execute the plugin from your current working directory:

```text
docker run --rm \
  -e DRONE_COMMIT_SHA=8f51ad7884c5eb69c11d260a31da7a745e6b78e2 \
  -e DRONE_COMMIT_BRANCH=master \
  -e DRONE_COMMIT_AUTHOR=octocat \
  -e DRONE_COMMIT_AUTHOR_EMAIL=octocat@github.com \
  -e DRONE_COMMIT_MESSAGE="DRONE-42 updated the readme" \
  -e DRONE_BUILD_NUMBER=43 \
  -e DRONE_BUILD_STATUS=success \
  -e DRONE_BUILD_LINK=https://cloud.drone.io \
  -e PLUGIN_CLOUD_ID=${JIRA_CLOUD_ID} \
  -e PLUGIN_CLIENT_ID=${JIRA_CLIENT_ID} \
  -e PLUGIN_CLIENT_SECRET=${JIRA_CLIENT_SECRET} \
  -e PLUGIN_PROJECT=${JIRA_PROJECT} \
  -e PLUGIN_PIPELINE=drone \
  -e PLUGIN_ENVIRONMENT=production \
  -e PLUGIN_STATE=successful \
  -w /drone/src \
  -v $(pwd):/drone/src \
  plugins/jira
```

## Plugin Settings
- `LOG_LEVEL` debug/info Level defines the plugin log level. Set this to debug to see the response from jira
- `CLOUD_ID` Atlassian Cloud ID (required)
- `CLIENT_ID` Atlassian Oauth2 Client ID (required)
- `CLIENT_SECRET` Atlassian Oauth2 Client Secret (required)
- `INSTANCE` Site Name (optional)
- `PROJECT` Project Name (required)
- `PIPELINE` Pipeline Name (optional)
- `ENVIRONMENT_NAME` Deployment environment (optional)
- `LINK` Link to deployment (optional)
- `STATE` State of the deployment (optional)

