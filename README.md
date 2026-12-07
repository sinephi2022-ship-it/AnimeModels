# 姿势木偶

画画时用的 3D 姿势参考：可以摆每个关节（包括手指）、踮脚，可以改焦距和透视、把镜头贴近细节。纯静态网页，不需要构建。

## 功能

- **模型**：木偶、动漫少女（VRM 示例）、Seed-san（VRM 示例）、4 个 VRoid 官方 CC0 少女模型（千驮谷 筱 / Vivi / Vita / Victoria）、初音未来（MMD 经典版），也支持直接导入你自己的 **ZIP 压缩包**（自动识别日文 Shift-JIS 文件名、支持包内多模型与 TGA 贴图）、模型文件夹或单文件（PMX / PMD / VRM / GLB / GLTF）。导入后可保存到浏览器本地（IndexedDB），下次打开直接出现在顶部模型列表，不会上传到服务器
- **摆姿势**：拖动关节点做 IK（拖手、脚、重心）；单击关节出现旋转手柄，配合 XYZ 数值微调
- **手**：8 种手势预设，每根手指单独调弯曲和张开
- **面部**：双眼 / 单独左右眼视线调节、精准「看镜头」与持续盯镜头、8 种常用表情预设，以及全部 MMD Morph / VRM 表情滑块微调
- **脚**：固定双脚（下蹲时膝盖自动弯曲）、左右脚分别踮脚与脚尖骨骼控制、自动贴地
- **镜头**：透视镜头焦距 10–200mm（可以保持人物大小不变只改透视）；鱼眼镜头 100–240°，三种映射（等距 / 立体 / 等立体角）、圆形或全画幅；镜头倾斜、8 个机位、视平线（鱼眼下是弯曲的）、三分线
- **渲染与滤镜**：12 种渲染方式（原始材质、原色描边、赛璐璐、石膏素描、结构网格、线稿轮廓、素描排线、明暗两分、三阶明暗、黑白剪影、法线视图、线框结构，描边粗细可调）与 8 种画面滤镜预设（含亮度/对比度/饱和度/色相/暗角微调）
- **其他**：头发/裙子防抖实时物理模拟（MMD Ammo.js 分离冲量防抖阻尼 + VRM SpringBone，支持风力/风向调节与一键定格）、高清 PNG 导出（1×–4× 超采样、透明背景与保留滤镜）、光照方向、头部大小、镜像、撤销 / 重做、保存和导出姿势 JSON、可收起的面板、快捷键（按 `?` 查看）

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
| `models/vrm/sendagaya-shino.vrm`、`vivi.vrm`、`vita.vrm`、`victoria-rubin.vrm` | VRoid Studio 官方示例模型，pixiv Inc.，取自 [madjin/vrm-samples](https://github.com/madjin/vrm-samples) | [CC0](https://creativecommons.org/publicdomain/zero/1.0/)（见各文件 VRM meta 与 [VRoid 说明](https://vroid.pixiv.help/hc/en-us/articles/4402614652569)） |
| `models/miku/` | MMD 附带的初音未来 v2 模型，作者 Animasa，取自 [three.js 示例](https://github.com/mrdoob/three.js/tree/r160/examples/models/mmd/miku) | 见 `models/miku/readme.txt`；角色版权属于 Crypton Future Media |
