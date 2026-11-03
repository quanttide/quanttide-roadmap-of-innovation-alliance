# qtcrowd 路线图

收口下线：信息迁往 quanttide-learn，qtcrowd 逐步下线。目标与 KR 见 profile 的 qtcrowd「重点（O/KR）」。

## 任务分解（顺序即依赖）

### 第一步：信息转移（crowd → learn）

1. 清点 6 个档案现状：2 个进行中（第二大脑创建插件、项目复盘系统），4 个待认领
2. 定迁移格式（待拍板，见下）
3. 逐文件迁移到 learn profile
4. crowd 侧收尾：更新 crowd profile README/AGENTS.md 口径，标记移交
5. 分层提交：learn profile → learn 域仓；crowd profile → crowd 域仓；两域仓指针 → quanttide 根仓

### 第二步：逐步下线 qtcrowd

1. 确认站点无未决认领
2. 禁用/删除 qtcrowd 仓的 deploy-site、deploy-provider workflow，停止继续发布
3. terraform 下线：CDN 域名 + quanttide.com DNS 记录 + FC provider
4. 移除两处子模块引用 + 更新相关 README
5. 不可逆收尾（单列，执行前停下确认）：删除 OSS 桶（站点桶 + qtcrowd-provider 桶）、archive qtcrowd 仓库

## 待拍板

1. 任务书转不转 learn 的 frontmatter 格式？（转=站点解析格式失效但符合 learn 约定；不转=只挪位置保留原格式）

已定：

- ~~往 qtclass 上线~~：取消，课堂将围绕课程体系重新做
- qtcloud-crowd：不在本次范围，只下线 qtcrowd

## 当前状态

- 三个 KR（见 profile qtcrowd「重点（O/KR）」）均未动；第一步卡在任务书格式拍板（见上方「待拍板」）。
