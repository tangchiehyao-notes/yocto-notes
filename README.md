# yocto-notes

## Repo 定位

這個 repository 用來整理 Yocto 對 Embedded Linux 與 Firmware 開發真正重要的觀念。
重點不是背指令，而是建立 build system、layer、recipe、dependency 與 image 生成的理解框架，之後方便補上實務經驗與面試答題素材。

## Yocto 在 Embedded Linux 中的角色

- Yocto 幫助團隊建立可重現、可維護、可客製化的 Embedded Linux build system。
- 它不只是編譯工具，而是把 BSP、套件、image、版本相依與發佈流程串起來的基礎設施。
- 對 Firmware Engineer 來說，理解 Yocto 可以幫助你更快定位 build 問題與系統組成來源。

## OpenBMC 與 Yocto 的關係

- OpenBMC 常見的發佈與建置流程建立在 Yocto 之上。
- 如果不了解 layer、recipe、bitbake task 與 image 組成，就很難真正看懂 OpenBMC build flow。
- 很多 OpenBMC 問題最終都會回到 Yocto build 或套件整合問題。

## 常見面試問題地圖

- Yocto 是什麼，與一般 package manager 或 build tool 有什麼不同
- layer、recipe、.bbappend、task 與 dependency 的角色
- image 與 package 如何組成
- build 失敗時怎麼查 log、task 與相依問題
- OpenBMC 為什麼會用 Yocto

## 學習順序

1. 先搞懂 Yocto 的角色與整體架構。
2. 再理解 Poky、BitBake、OpenEmbedded、layer 與 recipe 的分工。
3. 接著補上 .bbappend、task、dependency、image 與 package。
4. 最後把 build flow、debugging 與 OpenBMC 關聯串起來。

## 建議閱讀順序

1. [什麼是 Yocto](docs/01-what-is-yocto.md)
2. [Yocto 架構](docs/02-yocto-architecture.md)
3. [Poky、BitBake 與 OpenEmbedded](docs/03-poky-bitbake-and-openembedded.md)
4. [Layer](docs/04-layers.md)
5. [Recipe](docs/05-recipes.md)
6. [.bbappend](docs/06-bbappend.md)
7. [Task 與 Dependency](docs/07-tasks-and-dependencies.md)
8. [Image 與 Package](docs/08-images-and-packages.md)
9. [Yocto Build Flow](docs/09-yocto-build-flow.md)
10. [Yocto Build 除錯](docs/10-debugging-yocto-builds.md)
11. [OpenBMC 與 Yocto](docs/11-openbmc-and-yocto.md)
12. [面試題整理](docs/12-interview-questions.md)

## 文件結構

- `docs/`：各主題章節骨架
- `templates/`：章節模板與面試題模板
- `progress/`：學習進度與複盤 checklist

## 進度追蹤 Checklist

完整版本請看 [progress/learning-checklist.md](progress/learning-checklist.md)。

- [ ] 什麼是 Yocto
- [ ] Yocto 架構
- [ ] Poky、BitBake 與 OpenEmbedded
- [ ] Layer
- [ ] Recipe
- [ ] .bbappend
- [ ] Task 與 Dependency
- [ ] Image 與 Package
- [ ] Yocto Build Flow
- [ ] Yocto Build 除錯
- [ ] OpenBMC 與 Yocto
- [ ] 面試題整理
- [ ] 完成第一輪閱讀
- [ ] 能用自己的話說明 layer、recipe、task 關係
- [ ] 每章補上至少 1 個 build/debug 經驗
- [ ] 每章整理至少 3 題面試題
- [ ] 完成一次整體複盤
