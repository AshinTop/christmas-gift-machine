# 🎄 Christmas Gift Machine · 心动盲盒机

A festive mobile-first H5 gift experience for Christmas Eve. Spin the three reels, match the same blind box, and reveal a physical gift.

## 在线体验 / Play

[GitHub Pages](https://ashintop.github.io/christmas-gift-machine/)

- 首次访问及刷新均播放个人站 Ashin 卡通角色送礼开场动画（蓝色卫衣、圆眼镜与小机器人），可点击接礼物或跳过。
- 圣诞潮玩橱窗、装饰彩灯、独立转轮与可拖动摇杆。
- 三张相同商品才触发礼物掉落；转轮完整转动约 3.5 / 4.6 / 5.9 秒，可手动提前停止。
- 长按摇盒、滑开封条、查看奖品、保存凭证或免费重抽。
- 87 个来自中国大陆京东泡泡玛特商品目录的随机单盒候选（15 个星星人系列）（2026-12-24 快照）。
- 每轮三连概率：25%、40%、65%、100%；中奖时先以 50% / 50% 选择星星人与其他系列，再在选中组内等概率抽取，重抽避开上一款。
- 无需账户、无付费抽取、无自动下单。实际库存与价格以购买地区及商品页面为准。

## Local development

Static HTML, CSS, and vanilla JavaScript. No dependency installation or server is required; for local testing, serve the repository root, e.g.:

```sh
python -m http.server 8080
```

Open http://localhost:8080/.

## Note

Personal gift-selection experience, not affiliated with POP MART or JD.com. Product names, images and purchase links refer to the respective retailers and owners. Gifts are fulfilled by the gift giver, not by the website.
