# 姿势木偶

画画时用的 3D 姿势参考：可以摆每个关节（包括手指）、踮脚，可以改焦距和透视、把镜头贴近细节。纯静态网页，不需要构建。

## 功能

- **模型**：木偶、动漫少女（VRM 示例）、Seed-san（VRM 示例）、初音未来（MMD 经典版），也能打开你自己的 PMX / PMD / VRM / GLB / GLTF 模型（只在浏览器里读取，不会上传）
- **摆姿势**：拖动关节点做 IK（拖手、脚、重心）；单击关节出现旋转手柄，配合 XYZ 数值微调
- **手**：8 种手势预设，每根手指单独调弯曲和张开
- **脚**：固定双脚（下蹲时膝盖自动弯曲）、左右脚分别踮脚、自动贴地
- **镜头**：透视镜头焦距 10–200mm（可以保持人物大小不变只改透视）；鱼眼镜头 100–240°，三种映射（等距 / 立体 / 等立体角）、圆形或全画幅；镜头倾斜、8 个机位、视平线（鱼眼下是弯曲的）、三分线
- **其他**：光照方向、头部大小、镜像、撤销 / 重做、截图、保存和导出姿势 JSON、可收起的面板、快捷键（按 `?` 查看）

## 本地运行

浏览器直接打开 `index.html` 读不了模型文件，需要起一个本地服务器：

```bash
python3 -m http.server 8000
```

然后访问 http://localhost:8000 。three.js 和 three-vrm 是从 jsDelivr CDN 加载的。

## 模型授权

| 文件 | 来源 | 授权 |
| --- | --- | --- |
| `models/vrm/vrm-sample-girl.vrm` | [VRM1_Constraint_Twist_Sample](https://github.com/vrm-c/vrm-specification/tree/master/samples/VRM1_Constraint_Twist_Sample)，© 2022 pixiv Inc. | [VRM Public License 1.0](https://vrm.dev/licenses/1.0/)，允许再分发 |
| `models/vrm/seed-san.vrm` | [Seed-san](https://github.com/vrm-c/vrm-specification/tree/master/samples/Seed-san)，Seed-san model by VirtualCast, Inc. | [VRM Public License 1.0](https://vrm.dev/licenses/1.0/)，允许再分发，需要署名 |
| `models/miku/` | MMD 附带的初音未来 v2 模型，作者 Animasa，取自 [three.js 示例](https://github.com/mrdoob/three.js/tree/r160/examples/models/mmd/miku) | 见 `models/miku/readme.txt`；角色版权属于 Crypton Future Media |
