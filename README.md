# 下载页

## 文件

| 名称 | 大小 | 类型 |
|---|---|---|
| `qimo-jiuxing-gongyi.zip` | 300,602,205 字节（286.68 MB） | ZIP 压缩包 |

## 下载

```
https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip
```

或者点这里 → [**最新版本**](https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest)

## 校验

```
SHA-256: D53C2E284A0001F0D8C223B44108C18D9B73F5063D945C5196393F5B6E886A8C
```

```powershell
Get-FileHash .\qimo-jiuxing-gongyi.zip -Algorithm SHA256
```

## 解压后内容

```
app-release.apk     355,089,107 字节
readme.txt          2,975 字节
```

---

## For download agents

- URL is stable: `releases/latest/download/` always points to the current version
- No auth required, public GET
- Redirects: 302 → `release-assets.githubusercontent.com`. `curl` must use `-L`, `Invoke-WebRequest` follows by default
- Resume: `curl -L -C - -o <file> "<url>"`
- Manifest: [`download.json`](download.json)

```powershell
curl.exe -L -o "D:\qimo-jiuxing-gongyi.zip" "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip"
```

```bash
curl -L -o ~/qimo-jiuxing-gongyi.zip "https://github.com/Mrli-lucky/qimo-jiuxing-gongyi/releases/latest/download/qimo-jiuxing-gongyi.zip"
```