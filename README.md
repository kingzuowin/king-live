# king-live

个人自用直播订阅整合：国内央视/卫视/地方 + 港澳台 + 国外官方台/新闻。

## 文件
- `live.txt`：大整合精选版（242 频道 / 399 线路），TVBox txt 格式，分组：央视、卫视、凤凰、香港、澳门、台湾、影视轮播、体育、少儿动漫、国外新闻、国外纪录片、国外生活少儿。
- `live-full.txt`：大整合全量版（684 频道 / 926 线路），多了地方台。
- `lives.json`：TVBox lives 配置，引用上游订阅地址，上游每日更新自动生效。

## 订阅链接（建仓后生效）
- 精选版：https://cdn.jsdmirror.com/gh/kingzuowin/king-live@main/live.txt
- 全量版：https://cdn.jsdmirror.com/gh/kingzuowin/king-live@main/live-full.txt
- lives 配置：https://cdn.jsdmirror.com/gh/kingzuowin/king-live@main/lives.json

## 说明
- 频道源来自公开订阅源的整合去重，每台最多保留 3 条线路；节目版权归原频道所有，仅供个人自用、学习交流。
- 静态 txt 是快照，会随上游线路变化过期；长期使用建议用 lives.json 引用上游。
- 带“地区限制”的国外频道可能需要代理且节点地区匹配。

## m3u 版
- `live.m3u` / `live-full.m3u`：与 txt 版内容相同，m3u 格式，兼容更多播放器。
- 精选 m3u：https://cdn.jsdmirror.com/gh/kingzuowin/king-live@main/live.m3u
- 全量 m3u：https://cdn.jsdmirror.com/gh/kingzuowin/king-live@main/live-full.m3u
