# 双配置托管（Shadowrocket + Clash Verge）

两份文件只含分组和规则、引用各自订阅里的节点名，**不含订阅链接、节点密码/UUID、MITM 证书**。仓库被别人看到也只是规则，节点凭据不在这里。

## 文件

| 文件 | 给谁 | 说明 |
|---|---|---|
| `shadowrocket.conf` | 手机 Shadowrocket（小火箭） | 易风控服务走「🏠 纯净家宽」组，默认美国3家宽，手动选不自动跳 |
| `clash.yaml` | 电脑 Clash Verge（小猫咪） | Merge 覆写层，易风控服务走「🏠 易风控固定」组 |

## 更新方法

- **小火箭**：「配置」页 → 用 `shadowrocket.conf` 的 Raw 链接添加一次 → 以后点该配置的更新（或开自动更新）。节点仍来自手机本地订阅，配置只管分组规则。
- **小猫咪**：订阅页右键「魔戒.net」→ 编辑覆写（Edit Merge）→ 粘贴 `clash.yaml` 全部内容 → 保存 → 重新激活订阅。覆写层叠加在订阅之上，更新订阅不会冲掉规则，也不会覆盖订阅节点。以后改规则：重新粘贴新版内容即可（若你的 Verge 版本支持远程 Merge URL，可直接填 Raw 链接自动拉）。

## 易风控清单（固定出口，不自动跳变）

Muse（电脑单独固定日本-优化2）、Meta AI、Facebook、Instagram、Threads、WhatsApp、OpenAI/ChatGPT、Claude、Gemini、Reddit、X/Twitter、TikTok、PayPal。

## 已知限制（2026-12-25 实测）

- 手机订阅有纯净家宽/双ISP 节点，电脑订阅 41 个节点里**没有**家宽节点，两边订阅内容不一致。
- 电脑上易风控组默认固定普通节点「美国USLA-A」（实测最稳），风控强度不如手机家宽；电脑订阅更新出家宽节点后改 `clash.yaml` 组内节点即可。
- 电脑节点「香港HKT-A」实测两次超时，已剔除；HY2 节点为 UDP，未做 TCP 实测。
