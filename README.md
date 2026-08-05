# Douyin OpenAPI SDK for Go
本项目是抖音开放平台OpenAPI SDK 的Go语言实现。


## 要求
您需要确保本地安装的 go 环境版本大于等于 1.21.0.

## 安装
你可以使用 go mod 来管理你的依赖
```
go get github.com/bytedance/douyin-openapi-sdk-go
```

## 快速开始

下面的例子用 client_key / client_secret 换取 client_token，再用拿到的
access_token 调用一个业务接口：

```go
package main

import (
	"fmt"

	"github.com/alibabacloud-go/tea/tea"
	credential "github.com/bytedance/douyin-openapi-credential-go/client"
	openApiSdkClient "github.com/bytedance/douyin-openapi-sdk-go/client"
)

func main() {
	// 1. 初始化客户端
	opt := new(credential.Config).
		SetClientKey("your client_key").
		SetClientSecret("your client_secret")
	sdkClient, err := openApiSdkClient.NewClient(opt)
	if err != nil {
		panic(err)
	}

	// 2. 获取 client_token
	tokenReq := &openApiSdkClient.OauthClientTokenRequest{}
	tokenReq.SetClientKey("your client_key")
	tokenReq.SetClientSecret("your client_secret")
	tokenReq.SetGrantType("client_credential")

	tokenRes, err := sdkClient.OauthClientToken(tokenReq)
	if err != nil {
		panic(err)
	}
	accessToken := tokenRes.Data.AccessToken

	// 3. 用 access_token 调用业务接口
	ticketReq := &openApiSdkClient.JsGetticketRequest{}
	ticketReq.SetAccessToken(tea.StringValue(accessToken))

	ticketRes, err := sdkClient.JsGetticket(ticketReq)
	if err != nil {
		panic(err)
	}
	fmt.Println(ticketRes.String())
}
```

## 使用说明

### 创建客户端

`NewClient` 只需要 client_key 与 client_secret，一个客户端可以在多个 goroutine 中
复用，不需要每次调用都新建：

```go
opt := new(credential.Config).
	SetClientKey("your client_key").
	SetClientSecret("your client_secret")
sdkClient, err := openApiSdkClient.NewClient(opt)
```

### 超时与重试

客户端默认的连接超时是 1000ms、读超时是 5000ms，开启自动重试且最多尝试 3 次。用
`SetRuntimeOptions` 可以整体替换这些设置（五个字段都需要赋值）：

```go
sdkClient.SetRuntimeOptions(&openApiSdkClient.RuntimeOptions{
	ConnectTimeout: tea.Int(2000),
	ReadTimeout:    tea.Int(10000),
	Autoretry:      tea.Bool(true),
	MaxAttempts:    tea.Int(3),
	IgnoreSSL:      tea.Bool(true),
})
```

`Endpoint` 用于把请求指向自定义域名（例如联调环境）。它会覆盖所有未固定 Host 的
接口，不设置时每个接口使用自己的默认域名：

```go
sdkClient.Endpoint = tea.String("open.douyin.com")
```

### 发起调用

每个接口对应 `*Client` 上的一个方法，入参是 `XxxRequest`，返回 `*XxxResponse`。
请求结构体的字段都是指针，可以直接赋值，也可以用链式 setter：

```go
req := &openApiSdkClient.JsGetticketRequest{}
req.SetAccessToken(accessToken)

// 等价写法
req = &openApiSdkClient.JsGetticketRequest{
	AccessToken: tea.String(accessToken),
}
```

需要 access_token 的接口都有 `AccessToken` 字段，SDK 会把它写进 `access-token`
请求头，不需要自己拼 header。所有请求结构体还有一个 `Header map[string]*string`
字段，用于附加自定义请求头。

带 `require:"true"` 标记的字段在发请求前会被校验，缺失时直接返回错误、不会发出
请求。

响应结构体的字段同样是指针，读取前注意判空，或者用 `tea.StringValue` /
`tea.Int64Value` 这类函数取值。`String()` 方法会打印格式化后的完整响应，便于调试。

### 错误处理

以下三种情况都会以 `error` 返回：

- 请求参数校验失败；
- HTTP 状态码不是 200；
- 响应体里的 `err_no` 不为 0（业务错误）。

后两种返回的是 `*tea.SDKError`，可以断言出错误码和错误信息：

```go
res, err := sdkClient.JsGetticket(req)
if err != nil {
	var sdkErr *tea.SDKError
	if errors.As(err, &sdkErr) {
		fmt.Println("code:", tea.StringValue(sdkErr.Code))
		fmt.Println("message:", tea.StringValue(sdkErr.Message))
	}
	return err
}
```

注意：部分接口把业务错误放在 `extra.error_code` 等位置而不是顶层 `err_no`，这类
响应不会变成 `error`，需要自己检查响应体里的错误字段。

### 文件上传

上传类接口的参数类型是 `*util.FileField`，`Content` 是任意 `io.Reader`：

```go
import util "github.com/bytedance/douyin-openapi-util-go/client"

f, err := os.Open("./avatar.png")
if err != nil {
	return err
}
defer f.Close()

req := &openApiSdkClient.ImagexClientUploadRequest{}
req.SetAccessToken(accessToken)
req.SetImage(&util.FileField{
	Filename:    tea.String("avatar.png"),
	ContentType: tea.String("image/png"),
	Content:     f,
})

res, err := sdkClient.ImagexClientUpload(req)
```

开启自动重试时，请求体会被重新读取，因此 `Content` 建议传可重复读取的内容（例如
`bytes.NewReader`），或者对上传接口关闭自动重试。

### 调用 SDK 未覆盖的接口

新接口还没生成对应方法时，可以用 `CommonOpenAPI` 直接调用。它返回未解码的
`map[string]interface{}`，并且**不会**检查 `err_no`，业务错误需要自己判断：

```go
res, err := sdkClient.CommonOpenAPI(&openApiSdkClient.CommonRequest{
	Host:   tea.String("open.douyin.com"),
	Path:   tea.String("/js/getticket/"),
	Method: tea.String("GET"),
	Header: map[string]*string{
		"content-type": tea.String("application/json"),
		"access-token": tea.String(accessToken),
	},
	Query: map[string]*string{},
	Body:  map[string]interface{}{},
})
```

请求体只在 `content-type` 为 `application/json` 时按 JSON 发送，其他情况下 `Body`
会被忽略。

### 查找接口对应的方法

方法名大体上是接口路径去掉分隔符后的大驼峰形式，例如 `/oauth/client_token/` 对应
`OauthClientToken`；但并非严格一一对应，路径中的部分前缀会被省略（
`/tool/imagex/client_upload/` 对应的是 `ImagexClientUpload`）。按路径搜索最可靠：

```
grep -n 'Path:.*"/oauth/client_token/"' client/api_*.go
```

## 项目结构

调用入口位于 `client` 目录（与上游一致）：

```
client/client.go                Client、NewClient、invoke、CommonOpenAPI
client/api_<范围>.go             全部 639 个 API 方法，按方法名字母区间分成 2 个文件
client/models_<范围>.go          请求/响应结构体，按类型名字母区间分成 13 个文件
internal/transport/             共用的请求流水线：重试、错误判定、响应解码
```

所有方法都是 `*Client` 的方法，因此必须位于同一个包、同一个目录中，无法再按业务
域拆到子目录里。文件按名称的字母区间切分，每个文件约 1 万行；同一个类型的结构体
定义和它的 setter 始终在同一个文件内。

所有 API 方法都通过 `internal/transport` 发起请求。单个方法只声明与自己相关的
信息（HTTP 方法、路径、Host、Content-Type、Body 编码、access-token 头以及
query/body 参数），重试与错误处理逻辑只存在一份：

```go
func (client *Client) JsGetticket(request *JsGetticketRequest) (_result *JsGetticketResponse, _err error) {
	return invoke[JsGetticketResponse](client, request, &transport.Request{
		Method:      "GET",
		Path:        "/js/getticket/",
		Host:        client.GetHost("open.douyin.com"),
		Headers:     request.Header,
		ContentType: transport.ContentTypeJSON,
		TokenHeader: "access-token",
		Token:       request.AccessToken,
	})
}
```

## 发行说明
每个版本的详细更改记录在[发行说明](./ChangeLog.txt)中。


## 许可证
[Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Copyright 2024 ByteDance Ltd. and/or its affiliates.
