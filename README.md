<div align="center">

# 小红书数据接口，小红书API，自媒体数据获取，小红书爬虫服务

### 小红书、抖音等平台的数据 API 服务，源头资源，价格低廉，无中间商赚差价。

无需自行维护账号、Cookie、代理或处理复杂的风控与加密逻辑，通过标准 HTTP API 即可获取数据。

</div>

<p align="center">
  <a href="https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service"><img src="https://img.shields.io/badge/API_文档-0969da?style=for-the-badge" alt="API 文档"></a>
  <a href="https://t.me/luckfezx"><img src="https://img.shields.io/badge/Telegram_@luckfezx-24292f?style=for-the-badge" alt="Telegram @luckfezx"></a>
</p>

<table align="center">
  <tr>
    <td align="center" width="140"><a href="#xhs-app"><b>小红书 App</b></a><br><sub>8 类接口</sub></td>
    <td align="center" width="140"><a href="#xhs-web"><b>小红书 Web</b></a><br><sub>8 类接口</sub></td>
    <td align="center" width="140"><a href="#rnote-app"><b>rNote App</b></a><br><sub>6 类接口</sub></td>
    <td align="center" width="140"><a href="#douyin-app"><b>抖音 App</b></a><br><sub>6 类接口</sub></td>
    <td align="center" width="140"><a href="#pgy"><b>小红书蒲公英</b></a><br><sub>9 类接口</sub></td>
  </tr>
</table>

<p align="center">
  <a href="#services">接口服务</a> ·
  <a href="#examples">调用示例</a> ·
  <a href="#contact">联系方式</a>
</p>

<a id="services"></a>

## 接口服务

<table>
<tr>
<td width="50%" valign="top">

<a id="xhs-app"></a>

### 小红书 App

| 接口能力 | 说明 |
| :-- | :-- |
| **笔记详情** | 获取图文或视频笔记详情 |
| **视频笔记详情** | 获取视频笔记及视频资源信息 |
| **笔记搜索** | 按关键词搜索笔记，支持翻页 |
| **一级评论** | 获取笔记一级评论列表 |
| **二级评论** | 获取指定评论的回复列表 |
| **用户信息** | 获取小红书用户公开信息 |
| **用户作品列表** | 获取用户公开笔记列表 |
| **话题标签笔记** | 获取指定话题下的笔记列表 |

</td>
<td width="50%" valign="top">

<a id="xhs-web"></a>

### 小红书 Web

| 接口能力 | 说明 |
| :-- | :-- |
| **笔记详情** | 获取 Web 端笔记详情 |
| **笔记搜索** | 搜索公开笔记 |
| **用户搜索** | 搜索小红书用户 |
| **关联词搜索** | 获取关键词联想词 |
| **一级 / 二级评论** | 获取 Web 端评论数据 |
| **达人商品笔记** | 获取达人商品相关笔记 |
| **商品详情** | 获取商品公开信息 |
| **xsec_token 更新** | 更新后续请求需要的令牌 |

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a id="rnote-app"></a>

### rNote App

| 接口能力 | 说明 |
| :-- | :-- |
| **图文 / 视频详情** | 获取不同类型的笔记详情 |
| **笔记 / 用户搜索** | 搜索笔记或用户 |
| **用户作品 / 收藏** | 获取用户公开作品或收藏 |
| **评论 / 二级评论** | 获取笔记评论数据 |
| **商品搜索 / 详情 / 评论** | 获取公开电商数据 |
| **话题详情 / 话题笔记** | 获取话题及其笔记列表 |

</td>
<td width="50%" valign="top">

<a id="douyin-app"></a>

### 抖音 App

| 接口能力 | 说明 |
| :-- | :-- |
| **视频详情** | 获取公开视频信息 |
| **视频评论** | 获取视频一级评论 |
| **视频二级评论** | 获取评论回复 |
| **用户信息** | 获取用户公开资料 |
| **用户作品列表** | 获取用户公开视频列表 |
| **综合搜索** | 搜索公开视频与相关内容 |

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<a id="pgy"></a>

### 小红书蒲公英

| 接口能力 | 说明 | 接口能力 | 说明 |
| :-- | :-- | :-- | :-- |
| **作者信息** | 获取作者基础信息 | **达人列表** | 查询符合条件的达人 |
| **作者数据表现** | 获取作者数据指标 | **核心指标 / 数据概览** | 获取账号核心数据 |
| **作者成长表现** | 获取作者成长趋势 | **粉丝增长 / 粉丝标签** | 获取粉丝相关统计 |
| **作者笔记列表** | 获取作者公开笔记 | **笔记详情** | 获取蒲公英笔记数据 |
| **作者推广成本** | 获取推广成本参考数据 | | |

</td>
</tr>
</table>

> [!TIP]
> 完整参数、请求方式和返回示例请查看 [API 文档](https://api.galaxysapi.com/doc/?utm_source=github&utm_medium=readme&utm_campaign=xhs-api-service)。

<a id="examples"></a>

## 调用示例

**cURL**

```bash
curl -G 'https://api.galaxysapi.com/api/get_note_detail' \
  -H 'Authorization: YOUR_AUTH_KEY' \
  --data-urlencode 'note_id=NOTE_ID'
```

**Python**

```python
import requests

response = requests.get(
    "https://api.galaxysapi.com/api/get_note_detail",
    headers={"Authorization": "YOUR_AUTH_KEY"},
    params={"note_id": "NOTE_ID"},
    timeout=30,
)

print(response.json())
```

<a id="contact"></a>

## 联系方式

<p align="center">
  <a href="https://t.me/luckfezx"><img src="https://img.shields.io/badge/Telegram-@luckfezx-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram @luckfezx"></a>
</p>

> [!IMPORTANT]
> 请在遵守目标平台规则及相关法律法规的前提下使用本服务，不得用于侵犯个人隐私或其他非法用途。

---

最后更新：2026-12-04
