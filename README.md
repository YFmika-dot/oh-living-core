# Persistent Living World Core / 持续真实世界核心

[English](#english) · [中文](#中文)

## English

A source-patch extension for [OpenHistoria](https://github.com/Open-Historia/open-historia). This is an independently maintained extension; it requires the upstream game and the preceding feature modules.

### Features

- Persistent residents, stable identities, personal profiles and memory compression.
- Independent organizations and evidence-based knowledge propagation.
- City observations, local social feeds, divine identity and basic power execution.

### Installation

1. Clone upstream OpenHistoria and check out the exact base commit `b3239b5ee20600e62dd7c930047d92c0b504942d` on a fresh development branch.
2. Clone and apply the prerequisite repositories in the order shown below. For each module, run `git am /path/to/module/patches/*.patch` from the game checkout (apply files in numerical order).
3. Apply this module in the same way. Install upstream dependencies with `npm ci`; follow upstream instructions to run or build the game.
4. Run the relevant tests from the game checkout.

Prerequisites: None / 无

```bash
node --test src/runtime/livingWorld.test.js src/runtime/divineWorld.test.js src/runtime/divineSociety.test.js src/runtime/divineExecution.test.js src/runtime/livingFeed.test.js
```

### Status

Experimental, source-level integration. The patches target the pinned upstream revision. Newer upstream revisions may require conflict resolution.

## 中文

这是面向 [OpenHistoria](https://github.com/Open-Historia/open-historia) 的独立源码补丁扩展。运行时依赖原版游戏及前置功能模块。

### 功能

- 持续居民、稳定身份、人物档案与记忆压缩。
- 独立组织与基于证据的信息传播。
- 城市观察、地方社交动态、神明身份与基础神力执行。

### 安装

1. 克隆原版游戏，在独立开发分支检出基准提交 `b3239b5ee20600e62dd7c930047d92c0b504942d`。
2. 按下列顺序克隆前置模块，在游戏源码目录执行 `git am /path/to/module/patches/*.patch`，按文件编号依次应用补丁。
3. 同样应用本模块，执行 `npm ci` 安装依赖，并根据原版说明运行或构建。
4. 在游戏源码目录执行上方测试命令。

前置模块：None / 无

### 开发状态

实验性源码集成，补丁基于固定的上游版本。更新上游时可能需要处理合并冲突。

## Patch order / 补丁顺序

- `01-8c1c33e.patch` — feat: persistent living world and independent divine simulation
- `02-9a19796.patch` — fix: route divine social feed through real localities

## License / 许可证

AGPL-3.0-or-later, subject to the upstream license and notices. / 遵循上游 AGPL-3.0-or-later 许可证与版权声明。 See [LICENSE](LICENSE).
