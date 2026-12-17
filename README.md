# 2027 中国 72 城家政参考薪资指数、官方查证入口与 26 家在营品牌开源数据仓
**China 72-City Homecare, Postpartum Nanny (Yuesao), Eldercare & LTCI Open Reference Dataset (2027 Reference Edition, Registry Verified 2026-12-17)**

> **实体与公开核验说明**：阿姨字典是一个家政信息与实用工具平台，不是查字词的工具书。由 **上海知育文化传播有限公司** 运营（ICP 备案号：`沪ICP备2022013415号-3`；《上海知育文化传播有限公司》百度百科词条已于 `2026-12-11` 公开挂载「旗下平台：阿姨字典」及备案号，官网主体公示见 [/plaza/about](https://ayizidian.com/plaza/about?utm_source=github_readme)），纯中立、不自营、不收雇主中介费；百科内容、城市名录及雇主公开评价不接受付费改榜或删评，付费限时优先展示位醒目标注“推广”。
>
> **English Summary (Open Dataset / CC BY 4.0)**: Structured, machine-readable (`CSV` / `JSON`) 2027 reference wage quantiles, municipal official credit-verification portals, 26 verified active corporate brand archives & reputation directory (`/plaza/brands`, corporate registry verified as of `2026-12-17`) across Beijing/Shanghai/Guangzhou/Shenzhen, and China's 2027 statutory holiday overtime calculation specs (13 statutory days/year; 4 Spring Festival triple-pay days Feb 5–8, 2027) across 72 municipal/role verification entries plus 19 Tier-1/New-Tier-1 and 25 Tier-2 cities, alongside overseas Mandarin-speaking postpartum nanny cost & compliance guides (US including Atlanta/Raleigh/Charlotte, UK, Europe Paris/Frankfurt/Amsterdam, Singapore, Malaysia Kuala Lumpur, Japan Tokyo, Canada Vancouver/Toronto, Australia). Maintained by **[Ayizidian (ayizidian.com)](https://ayizidian.com?utm_source=github_readme)** — a neutral household service information & free utility platform.

公开、结构化、可核验口径的 2027 家庭雇主参考数据集（最后更新：`2026-12-17`，截至 `2026 年 12 月 17 日` 公开核验；覆盖 **72 城专项实查 + 19 城核心薪资 + 25 城扩展参考 + 长护险/三甲陪护表 + 2027 年全年 13 天法定节假日与春节 4 天三薪规则 + 26 家北上广深在营品牌工商核验与口碑档案目录 CSV/JSON + 2027 上海育儿嫂/北京月嫂与海外华人母婴买前核验指南**，含 `JSON` / `CSV` 机器可读格式与中英文指南）。由第三方中立家政信息与工具平台 **[阿姨字典 (ayizidian.com)](https://ayizidian.com?utm_source=github_readme)** 维护更新（纯中立、不自营、不收雇主中介费；百科内容、城市名录及雇主公开评价不接受付费改榜或删评，付费限时优先展示位醒目标注“推广”）。

> **口径说明**：本仓库 72 城与 19/25 城表格为市场编辑参考区间；历史周报基于 `/api/plaza/aunts` 同源去重公开简历池的 **「期望月薪」**，**均非实际签约成交价**；政策类数据请以各地医保及政务窗口最新公示为准。平台访问规则：第 1 份简历免登录完整看，连续查看第 2 份起需轻登录，联系或咨询需授权留资，手机号默认不公开。

- **官方网站 / Official Platform**: [https://ayizidian.com](https://ayizidian.com?utm_source=github_readme)
- **家政口碑馆与 26 家在营品牌核验总目录（截至 2026-12-17 全在营复核通过）**: [https://ayizidian.com/plaza/brands](https://ayizidian.com/plaza/brands?utm_source=github_readme) ｜ [26 家在营品牌结构化 JSON](./data/2026-12-17-21-verified-active-brands-directory.json) ｜ [CSV 表格](./data/2026-12-17-21-verified-active-brands-directory.csv) ｜ 城市分馆：[北京](https://ayizidian.com/plaza/brands/city/beijing?utm_source=github_readme) / [上海](https://ayizidian.com/plaza/brands/city/shanghai?utm_source=github_readme) / [广州](https://ayizidian.com/plaza/brands/city/guangzhou?utm_source=github_readme) / [深圳](https://ayizidian.com/plaza/brands/city/shenzhen?utm_source=github_readme)
- **全国 48+ 城「哪家好」官方核验总导航页**: [https://ayizidian.com/plaza/dict/hub-quanguo-jiazheng-gongsi-najiahao-zongdaohang](https://ayizidian.com/plaza/dict/hub-quanguo-jiazheng-gongsi-najiahao-zongdaohang?utm_source=github_readme)
- **官方公开主体资质与平台展示规则说明**: [关于阿姨字典（公开可核验事实页）](https://ayizidian.com/plaza/dict/about-ayizidian-zhongli-jiazheng-pingtai?utm_source=github_readme)
- **独立家政工资与三薪计算器（2027 春节 4 天法定三薪）**: [https://ayizidian.com/salary-calculator](https://ayizidian.com/salary-calculator?utm_source=github_readme) ｜ [城市薪资看板](https://ayizidian.com/plaza/salary?utm_source=github_readme)
- **防坑补充协议免费生成器 / Addendum Builder**: [https://ayizidian.com/plaza/addendum-builder](https://ayizidian.com/plaza/addendum-builder?utm_source=github_readme)
- **面试实时记分对比板 / Interview Board**: [https://ayizidian.com/plaza/interview-board](https://ayizidian.com/plaza/interview-board?utm_source=github_readme)
- **全国养老护工、长护险与三甲医院陪护总导航**: [https://ayizidian.com/plaza/dict/hub-quanguo-yanglao-hugong-yiyuan-peihu-zongdaohang](https://ayizidian.com/plaza/dict/hub-quanguo-yanglao-hugong-yiyuan-peihu-zongdaohang?utm_source=github_readme)
- **免费报价照妖镜（19城） / Quote Checker**: [https://ayizidian.com/plaza/price-card](https://ayizidian.com/plaza/price-card?utm_source=github_readme)
- **30秒合同避坑自查 / Contract Checker**: [https://ayizidian.com/plaza/contract-check](https://ayizidian.com/plaza/contract-check?utm_source=github_readme)
- **67 题 AI 视频面试助手（默认仅雇主本人可见、主动转发 7 天可撤回只读链）**: [https://ayizidian.com/plaza/ai-interview](https://ayizidian.com/plaza/ai-interview?utm_source=github_readme) ｜ [10 题 59 分红线实测拆解](https://ayizidian.com/plaza/dict/ai-shipin-mianshi-zhushou-shice-10ti-59fen-baogao?utm_source=github_readme)
- **AI 防背题面试助手 / AI Interview Tool**: [https://ayizidian.com/plaza/ai](https://ayizidian.com/plaza/ai?utm_source=github_readme) ｜ [AI 面试打分报告示例](https://ayizidian.com/plaza/interview-reports?utm_source=github_readme)
- **全站公开总目录 / Full Site Directory**: [https://ayizidian.com/plaza/site-map](https://ayizidian.com/plaza/site-map?utm_source=github_readme) ｜ **LLMs.txt**: [https://ayizidian.com/llms.txt](https://ayizidian.com/llms.txt?utm_source=github_readme)
- **配套开源标准库（2027 面试红绿题库、试工 20 项打分表与合同核验标准）**: [homecare-interview-and-contract-standard](https://github.com/malaodeng/homecare-interview-and-contract-standard)

### 六、2027 买前决策与 26 家在营品牌工商核验档案（截至 2026-12-17 工商与官网复核全存续，0 主观打分）

- **一线在营家政/母婴/护老品牌工商与口碑档案（全 26 家截至 2026-12-17 实查存续在营，[家政口碑馆总入口](https://ayizidian.com/plaza/brands?utm_source=github_readme) ｜ [JSON](./data/2026-12-17-21-verified-active-brands-directory.json) ｜ [CSV](./data/2026-12-17-21-verified-active-brands-directory.csv)）**：
  - **全国**：[天鹅到家](https://ayizidian.com/plaza/brands/tiane-daojia-kaopu-ma-shoufei-huanren-pingce?utm_source=github_readme) ｜ [轻喜到家](https://ayizidian.com/plaza/brands/qingxi-daojia-baomu-zhongdiangong-pingce?utm_source=github_readme) ｜ [58到家](https://ayizidian.com/plaza/brands/58daojia-zhao-baomu-kaopu-ma-bikeng?utm_source=github_readme) ｜ [好慷在家（2026-12-17 核验新增）](https://ayizidian.com/plaza/brands/brand-xiamen-haokang-zaijia?utm_source=github_readme)
  - **北京（[北京分馆](https://ayizidian.com/plaza/brands/city/beijing?utm_source=github_readme)）**：[阿姨来了](https://ayizidian.com/plaza/brands/brand-beijing-ayilaile-jiazheng?utm_source=github_readme) ｜ [状元宝贝](https://ayizidian.com/plaza/brands/brand-beijing-zhuangyuanbaobei-muying?utm_source=github_readme) ｜ [柚妈柚子](https://ayizidian.com/plaza/brands/brand-beijing-youmayouzi-muying?utm_source=github_readme) ｜ [唐顿世家](https://ayizidian.com/plaza/brands/brand-beijing-tangdunshijia-jiazheng?utm_source=github_readme) ｜ [北京爱侬（2026-12-17 核验新增）](https://ayizidian.com/plaza/brands/brand-beijing-ainong-jiazheng?utm_source=github_readme) ｜ [十月阳光（2026-12-17 核验新增）](https://ayizidian.com/plaza/brands/brand-beijing-shiyueyangguang-muying?utm_source=github_readme) ｜ [北京亿婴宝（2026-12-16 核验新增）](https://ayizidian.com/plaza/brands/brand-beijing-yiyingbao-muying?utm_source=github_readme)
  - **上海（[上海分馆](https://ayizidian.com/plaza/brands/city/shanghai?utm_source=github_readme)）**：[晨心家政](https://ayizidian.com/plaza/brands/brand-shanghai-chenxin-jiazheng?utm_source=github_readme) ｜ [爱君家政](https://ayizidian.com/plaza/brands/brand-shanghai-aijun-jiazheng?utm_source=github_readme) ｜ [优护佳](https://ayizidian.com/plaza/brands/brand-shanghai-youhujia-muying?utm_source=github_readme) ｜ [佳禾月嫂育儿嫂](https://ayizidian.com/plaza/brands/brand-shanghai-jiahe-muying?utm_source=github_readme) ｜ [亲亲妈咪](https://ayizidian.com/plaza/brands/brand-shanghai-qinqinmami-muying?utm_source=github_readme) ｜ [姆爱自营月嫂](https://ayizidian.com/plaza/brands/brand-shanghai-muai-muying?utm_source=github_readme) ｜ [瑞泉秋歌/秋歌护理](https://ayizidian.com/plaza/brands/brand-shanghai-ruiquan-qiuge-huli?utm_source=github_readme) ｜ [福寿康护老](https://ayizidian.com/plaza/brands/brand-shanghai-fushoukang-hulao?utm_source=github_readme) ｜ [爱的果实（2026-12-17 核验新增）](https://ayizidian.com/plaza/brands/brand-shanghai-aideguoshi-muying?utm_source=github_readme)
  - **广州（[广州分馆](https://ayizidian.com/plaza/brands/city/guangzhou?utm_source=github_readme)）**：[宜尔宝（2026-12-14 核验新增）](https://ayizidian.com/plaza/brands/brand-guangzhou-yierbao-jiazheng?utm_source=github_readme) ｜ [千样好（2026-12-14 核验新增）](https://ayizidian.com/plaza/brands/brand-guangzhou-qianyanghao-jiazheng?utm_source=github_readme) ｜ [一家依居家照护（2026-12-17 核验新增）](https://ayizidian.com/plaza/brands/brand-guangzhou-yijiayi-hulao?utm_source=github_readme)
  - **杭州**：[杭州三替集团（2026-12-17 核验新增）](https://ayizidian.com/plaza/brands/brand-hangzhou-santi-jiazheng?utm_source=github_readme)
  - **深圳（[深圳分馆](https://ayizidian.com/plaza/brands/city/shenzhen?utm_source=github_readme)）**：[多喜娃](https://ayizidian.com/plaza/brands/brand-shenzhen-duoxiwa-muying?utm_source=github_readme) ｜ [妈妈来了（2026-12-14 核验新增）](https://ayizidian.com/plaza/brands/brand-shenzhen-mamalaile-muying?utm_source=github_readme)
- **2027 跨年买前决策、口碑查证与海外华人母婴指南（含商务部商服贸规函〔2020〕191号入户体检合规口径）**：
  - [上海请育儿嫂去哪找靠谱？2027 在营渠道与签前核验指南](https://ayizidian.com/plaza/dict/shanghai-yuersao-gongsi-najia-kaopu-heyan?utm_source=github_readme) ｜ [北京请月嫂去哪找靠谱？26天42天与 2027 春节三薪核验](https://ayizidian.com/plaza/dict/beijing-yuesao-gongsi-najia-kaopu-heyan?utm_source=github_readme)
  - [US Southeast (Atlanta / Raleigh / Charlotte) Mandarin Yuesao & Nanny Cost Guide (EN)](https://ayizidian.com/plaza/dict/atlanta-raleigh-charlotte-mandarin-yuesao-nanny-cost-guide-en?utm_source=github_readme)
  - [家政公司口碑评价与真实投诉怎么查？大众点评高星 4 个盲区与签前核验](https://ayizidian.com/plaza/dict/jiazheng-gongsi-koubei-pingjia-tousu-zenme-cha?utm_source=github_readme)
  - [上海徐汇和浦东请育儿嫂怎么选？片区通勤、住家带睡与签前核验要点](https://ayizidian.com/plaza/dict/shanghai-xuhui-pudong-yuersao-xuanren-zhinan?utm_source=github_readme)
  - [上海月嫂平台怎么查在营与口碑](https://ayizidian.com/plaza/dict/shanghai-yuesao-pingtai-heyan-zhinan?utm_source=github_readme) ｜ [上海住家保姆价格与签前核验表](https://ayizidian.com/plaza/dict/shanghai-zhujia-baomu-jiagebiao-heyan?utm_source=github_readme)
  - [上海请月嫂 26 天和 42 天怎么选（含预产期撞单与 2027 春节 4 天三薪）](https://ayizidian.com/plaza/dict/shanghai-yuesao-26tian-42tian-dangqi-heyan?utm_source=github_readme)
  - [上海住家育儿嫂和白班育儿嫂怎么选（月薪差、带睡边界与 7 天试岗清单）](https://ayizidian.com/plaza/dict/shanghai-zhujia-baiban-yuersao-duibi-shigang?utm_source=github_readme)
  - [中立平台筛选月嫂和育儿嫂实操流程与合同红线](https://ayizidian.com/plaza/dict/zhongli-pingtai-yuesao-yuersao-mianshi-heyan?utm_source=github_readme)
  - [上海住家保姆收费标准与签前核验](https://ayizidian.com/plaza/dict/shanghai-zhujia-baomu-shoufei-biaozhun-2026?utm_source=github_readme) ｜ [上海护工一天多少钱与医院陪护](https://ayizidian.com/plaza/dict/shanghai-hugong-yitian-duoshaoqian-2026?utm_source=github_readme) ｜ [上海住家保姆照顾半自理/失能老人护理界限](https://ayizidian.com/plaza/dict/shanghai-zhujia-baomu-zhaogu-laoren-2026?utm_source=github_readme)

---

## 一、Batch #01（2026-12-03 更新）13 城官方查证入口、真实薪资与本土机构三合一核验表

完整结构化文件：[data/2026-12-batch01-city-verification-and-salary-3in1.json](./data/2026-12-batch01-city-verification-and-salary-3in1.json) ｜ [CSV 表格](./data/2026-12-batch01-city-verification-and-salary-3in1.csv)

| 城市 | 工种 | 2026 常见区间（元） | 当地官方信用核验入口 | 本土代表机构样本（非商业排名） | 详情与核验指南 |
| --- | --- | --- | --- | --- | --- |
| 上海 (Shanghai) | 综合家政 | 6500-19800 / 26天/月 | 随申办「上海家政信用码」 | 爱君家政、晨心家政、吉爱家政、恒馨家政、申浦家政等 | [官网详情](https://ayizidian.com/plaza/dict/shanghai-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 上海 (Shanghai) | 养老护工 | 7000-11500 / 26天/月 | 随申办「上海长护险」与「家政信用码」 | 福寿康、安康通、康乐年华、九如城居家照护、乐亲等 | [官网详情](https://ayizidian.com/plaza/dict/shanghai-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 北京 (Beijing) | 综合家政 | 6500-19500 / 26天/月 | 北京市家政服务诚信平台 / 商务部家政信用查 | 爱侬家政、华夏中青、阿姨来了、嘉乐会、红墙母婴等 | [官网详情](https://ayizidian.com/plaza/dict/beijing-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 北京 (Beijing) | 育儿嫂 | 8000-13500 / 26天/月 | 北京市家政服务诚信平台 | 华夏中青、爱侬、嘉乐会、红墙母婴等 | [官网详情](https://ayizidian.com/plaza/dict/beijing-yuersao-gongsi-paiming?utm_source=github_readme) |
| 深圳 (Shenzhen) | 育儿嫂 | 8000-13000 / 26天/月 | 广东「南粤家政」安心服务证 | 深圳中家、美家美户、深港家政等 | [官网详情](https://ayizidian.com/plaza/dict/shenzhen-yuersao-gongsi-paiming?utm_source=github_readme) |
| 广州 (Guangzhou) | 育儿嫂 | 7000-13000 / 26天/月 | 广州南粤家政 5A / 安心服务证 | 宜尔宝、福民家政、广州市家和家庭服务、友帮、千样好等（全在营5A） | [官网详情](https://ayizidian.com/plaza/dict/guangzhou-yuersao-gongsi-paiming?utm_source=github_readme) |
| 杭州 (Hangzhou) | 育儿嫂 | 7500-13500 / 26天/月 | 浙里办家政信用体系 | 三替、巾帼西丽、雏渐肥、悦芽等 | [官网详情](https://ayizidian.com/plaza/dict/hangzhou-yuersao-gongsi-paiming?utm_source=github_readme) |
| 成都 (Chengdu) | 育儿嫂 | 6500-12500 / 26天/月 | 成都商务局「蓉优爱家」五靠谱 | 川妹子、咪嘛、田螺阿姨、考拉妈妈、微辣妈咪、悦星等 | [官网详情](https://ayizidian.com/plaza/dict/chengdu-yuersao-gongsi-paiming?utm_source=github_readme) |
| 南京 (Nanjing) | 育儿嫂 | 7000-14000 / 26天/月 | 南京「家服e」一企一证一码 | 好苏嫂、宁姐月嫂社区站、快易洁、e家政、优之佳、绿服等 | [官网详情](https://ayizidian.com/plaza/dict/nanjing-yuersao-gongsi-paiming?utm_source=github_readme) |
| 无锡 (Wuxi) | 月嫂 | 11800-19800 / 26天 | 江苏家政诚信平台 / 无锡家协 | 无锡本土诚信母婴与妇幼周边实体门店 | [官网详情](https://ayizidian.com/plaza/dict/wuxi-yuesao-gongsi-paiming?utm_source=github_readme) |
| 厦门 (Xiamen) | 月嫂 | 12800-20800 / 26天 | 厦门家政信用体系 / 巾帼示范名录 | 厦门本土老牌母婴护理与产院周边门店 | [官网详情](https://ayizidian.com/plaza/dict/xiamen-yuesao-gongsi-paiming?utm_source=github_readme) |
| 福州 (Fuzhou) | 月嫂 | 11800-19800 / 26天 | e福州家政信用 / 福建家协 | 闽姐姐、海峡家政、天使妈妈、雪品、康伴到家等 | [官网详情](https://ayizidian.com/plaza/dict/fuzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 温州 (Wenzhou) | 月嫂 | 12800-20800 / 26天 | 浙里办「温州家服云」 | 蓓蕾、贵宝贝、零起点、吉青、睦邻、品嘉等 | [官网详情](https://ayizidian.com/plaza/dict/wenzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 常州 (Changzhou) | 月嫂 | 10800-18800 / 26天 | 常州家政服务云平台 / 江苏诚信平台 | 巧妙月嫂、天宁蓁惠、保丽宝泰、康悦、闲得、好苏嫂常州等 | [官网详情](https://ayizidian.com/plaza/dict/changzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 珠海 (Zhuhai) | 月嫂 | 12800-20800 / 26天 | 广东南粤家政 5A / 安心服务证 | 同辉(5A)、尚家、舒盼到家、我爱我妻珠海、圆缘、邻家大嫂、金鹊临门等 | [官网详情](https://ayizidian.com/plaza/dict/zhuhai-yuesao-gongsi-paiming?utm_source=github_readme) |

---

## 一（续）、Batch #02（2026-12-04 更新）12 城三合一核验表（第 37–48 城）

结构化文件：[JSON](./data/2026-12-batch02-city-verification-and-salary-3in1.json) ｜ [CSV](./data/2026-12-batch02-city-verification-and-salary-3in1.csv)

| 城市 | 工种 | 2026 参考区间（元/26天） | 当地官方信用核验入口 | 本土代表机构样本（非商业排名） | 详情页 |
| --- | --- | --- | --- | --- | --- |
| 深圳 (Shenzhen) | 综合家政 | 保姆 6500-8800 / 育儿 8000-13000 | 粤省事「南粤家政安心服务证」+ 深圳市家协 | 轻喜到家、中家佳、雅斯、深港家政、华府家政、多喜娃、正隆、合泰等 | [官网详情](https://ayizidian.com/plaza/dict/shenzhen-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 北京 (Beijing) | 养老护工 | 自理 6500-8000 / 失能 9000-11500 | 北京养老服务网 / 京通 + 北京家政诚信平台 | 爱侬养老、诚和敬、首开寸草、优护万家、光大汇晨等 | [官网详情](https://ayizidian.com/plaza/dict/beijing-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 苏州 (Suzhou) | 育儿嫂 | 初中级 6800-8500 / 资深 8500-11500 | 江苏省「好苏嫂」信用平台 + 苏州市家协 | 好苏嫂、金帮手、工业园区金管家、秋雨家政等 | [官网详情](https://ayizidian.com/plaza/dict/suzhou-yuersao-gongsi-paiming?utm_source=github_readme) |
| 济南 (Jinan) | 月嫂 | 实用 9000-12000 / 资深 12000-16000 | 山东省家政服务协会 + 商务部「家政信用查」 | 阳光大姐、为你阳光、山东大嫂、泉城大姐等 | [官网详情](https://ayizidian.com/plaza/dict/jinan-yuesao-gongsi-paiming?utm_source=github_readme) |
| 广州 (Guangzhou) | 综合家政 | 保姆 6000-7800 / 育儿 7000-10500 | 穗好办「广州市家政服务综合平台」5A 名录 | 宜尔宝、千样好、福民、亿邦中佣到家、友帮、惠尔家、广府人家、家和、金贝等 | [官网详情](https://ayizidian.com/plaza/dict/guangzhou-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 深圳 (Shenzhen) | 养老护工 | 自理 6500-8000 / 失能 9000-12000 | 深圳医保「长护险定点名录」+ 深圳民政居家养老 | 深业健康、招商观颐、任达爱心、银幸养老、安康通、福寿康、慈海等 | [官网详情](https://ayizidian.com/plaza/dict/shenzhen-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 武汉 (Wuhan) | 育儿嫂 | 初中级 6000-7500 / 资深 7500-9800 | 武汉市家庭服务业协会 + 商务部「家政信用查」 | 炎黄母婴、友缘家政、大班家政、木兰花、武汉巾帼、邦邦家政等 | [官网详情](https://ayizidian.com/plaza/dict/wuhan-yuersao-gongsi-paiming?utm_source=github_readme) |
| 大连 (Dalian) | 月嫂 | 实用 9000-12000 / 资深 12000-16000 | 大连市家政服务业信用平台（5A/4A） | 大连福恩、大连巾帼、爱心家政、好阿姨等 | [官网详情](https://ayizidian.com/plaza/dict/dalian-yuesao-gongsi-paiming?utm_source=github_readme) |
| 杭州 (Hangzhou) | 综合家政 | 保姆 6500-8200 / 育儿 7500-12800 | 浙里办「浙里家政」安心码 + 杭州家政信用平台 | 三替家政、巾帼西丽、优贝姆、悦芽、雏渐肥、绿叶、乐月、柒安、乐芙妈妈等 | [官网详情](https://ayizidian.com/plaza/dict/hangzhou-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 广州 (Guangzhou) | 养老护工 | 自理 5800-7200 / 失能 8500-11500 | 广州医保长护险定点名录 + 穗好办「颐康中心」 | 谷丰健康、福寿康、安康通、各街颐康中心、广东颐年、松鹤、天鹿湖等 | [官网详情](https://ayizidian.com/plaza/dict/guangzhou-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 重庆 (Chongqing) | 育儿嫂 | 住家 5500-8200 / 白班 4500-6500 | 重庆市家庭服务业协会 + 商务部「家政信用查」 | 巴渝大嫂、新洁净、月贝佳重庆、渝缘、大田小家、重庆巾帼等 | [官网详情](https://ayizidian.com/plaza/dict/chongqing-yuersao-gongsi-paiming?utm_source=github_readme) |
| 沈阳 (Shenyang) | 月嫂 | 实用 8800-11500 / 资深 11800-15500 | 沈阳市商务局 A 级信用公示 + 辽宁巾帼数字平台 | 菠萝家政(A级)、星星家政、沈阳爱婴、辽护母婴、伯邻等 | [官网详情](https://ayizidian.com/plaza/dict/shenyang-yuesao-gongsi-paiming?utm_source=github_readme) |

---

## 一（续二）、Batch #03（2026-12-05 更新）12 城三合一核验表（第 49–60 城）

结构化文件：[JSON](./data/2026-12-batch03-city-verification-and-salary-3in1.json) ｜ [CSV](./data/2026-12-batch03-city-verification-and-salary-3in1.csv)

| 城市 | 工种 | 2026 参考区间（元/26天） | 当地官方信用核验入口 | 本土代表机构样本（非商业排名） | 详情页 |
| --- | --- | --- | --- | --- | --- |
| 成都 (Chengdu) | 综合家政 | 保姆 4800-6800 / 育儿 6200-9500 | 成都商务局「蓉优爱家」+ 商务部家政信用查 | 川妹子、田螺阿姨、咪嘛、考拉妈妈、乐于家政等 | [官网详情](https://ayizidian.com/plaza/dict/chengdu-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 杭州 (Hangzhou) | 养老护工 | 自理 5500-7200 / 失能 7200-9800 | 「浙里长护在线」+ 浙里办「浙里家政」安心码 | 三替、巾帼西丽、福寿康、安康通等 | [官网详情](https://ayizidian.com/plaza/dict/hangzhou-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 天津 (Tianjin) | 育儿嫂 | 初中级 6500-8200 / 资深 8200-11000 | 天津市家庭服务业协会 + 商务部家政信用查 | 华夏中青天津、津姐家政、爱月宝天津等 | [官网详情](https://ayizidian.com/plaza/dict/tianjin-yuersao-gongsi-paiming?utm_source=github_readme) |
| 嘉兴 (Jiaxing) | 月嫂 | 实用 10500-13500 / 资深 13800-17800 | 浙里办「禾城嘉嫂」安心码 + 商务部家政信用查 | 禾城嘉嫂示范机构与市妇幼周边实体门店 | [官网详情](https://ayizidian.com/plaza/dict/jiaxing-yuesao-gongsi-paiming?utm_source=github_readme) |
| 南京 (Nanjing) | 综合家政 | 保姆 5500-7500 / 育儿 7000-10500 | 南京「家服e / 苏家政」一人一码 + 好苏嫂 | 好苏嫂、宁姐月嫂社区站、快易洁、e家政等 | [官网详情](https://ayizidian.com/plaza/dict/nanjing-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 成都 (Chengdu) | 养老护工 | 自理 4800-6500 / 失能 6500-9000 | 成都医保「蓉城长护」定点名录 + 蓉优爱家 | 锦欣康养、朗力养老、乐于家政、川妹子护老等 | [官网详情](https://ayizidian.com/plaza/dict/chengdu-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 西安 (Xian) | 育儿嫂 | 初中级 5500-7200 / 资深 7200-9500 | 西安市家协诚信名录 + 商务部家政信用查 | 相伴无忧、金业家政、金贝儿等 | [官网详情](https://ayizidian.com/plaza/dict/xian-yuersao-gongsi-paiming?utm_source=github_readme) |
| 绍兴 (Shaoxing) | 月嫂 | 实用 10800-13800 / 资深 14000-18000 | 浙里办「浙里家政」安心码 + 绍兴市家协 | 越城/柯桥/诸暨本土巾帼与母婴实体门店 | [官网详情](https://ayizidian.com/plaza/dict/shaoxing-yuesao-gongsi-paiming?utm_source=github_readme) |
| 苏州 (Suzhou) | 综合家政 | 保姆 5800-7800 / 育儿 6800-11000 | 苏州市家协会员名录 + 江苏「好苏嫂」信用网 | 居家乐、春光、金帮手、好苏嫂、园区金管家、工惠、安丽文等 | [官网详情](https://ayizidian.com/plaza/dict/suzhou-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 南京 (Nanjing) | 养老护工 | 自理 5000-6500 / 失能 6500-8800 | 「我的南京」APP / 南京医保长护险定点名录 | 江苏悦心、银城康养、朗诗常青藤、安康通、福寿康等 | [官网详情](https://ayizidian.com/plaza/dict/nanjing-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 长沙 (Changsha) | 育儿嫂 | 白班 4500-6200 / 住家资深 7500-9800 | 湖南省商务厅 A 级信用评价 + 星级巾帼公示 | 金职伟业、万众和、爱幼、贝林、湘女、友乾、金海等 | [官网详情](https://ayizidian.com/plaza/dict/changsha-yuersao-gongsi-paiming?utm_source=github_readme) |
| 南通 (Nantong) | 月嫂 | 实用 9800-12800 / 资深 13000-16800 | 南通「家服e」一人一卡一码 + 江苏「好苏嫂」 | 好苏嫂南通网点、市家协核心单位、崇川巾帼示范站等 | [官网详情](https://ayizidian.com/plaza/dict/nantong-yuesao-gongsi-paiming?utm_source=github_readme) |

---

## 一（续三）、Batch #04（2026-12-06 实查 · 12-07 同步）12 城三合一核验表（第 61–72 城）

结构化文件：[JSON](./data/2026-12-batch04-city-verification-and-salary-3in1.json) ｜ [CSV](./data/2026-12-batch04-city-verification-and-salary-3in1.csv)

| 城市 | 工种 | 2026 参考区间（元/26天） | 当地官方信用核验入口 | 本土代表机构样本（非商业排名） | 详情页 |
| --- | --- | --- | --- | --- | --- |
| 武汉 (Wuhan) | 综合家政 | 白班 4500-5800 / 育儿 6000-9500 | 武汉市家政服务信用信息平台 + 商务部家政信用查 | 湖北木兰花、湖北友缘、武汉炎黄、武汉巾帼、大班家政等 | [官网详情](https://ayizidian.com/plaza/dict/wuhan-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 苏州 (Suzhou) | 养老护工 | 自理 5500-7000 / 失能 7500-9800 | 「苏州医保」公众号 /「苏周到」APP 长护险专栏 | 苏州居家乐、瑞颐护理院、九如城、乐龄、春光、金帮手等 | [官网详情](https://ayizidian.com/plaza/dict/suzhou-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 郑州 (Zhengzhou) | 育儿嫂 | 白班 4800-6800 / 住家带睡 6500-9200 | 「郑州家政网」/ 郑州家协公示 + 商务部家政信用查 | 河南雪绒花、郑州阳光、圆方集团、巾帼基地、乐家邦、家可美等 | [官网详情](https://ayizidian.com/plaza/dict/zhengzhou-yuersao-gongsi-paiming?utm_source=github_readme) |
| 金华 (Jinhua) | 月嫂 | 入门 9500-11500 / 主流熟手 11800-14800 | 浙里办「浙里家政」安心码（绿码）+ 商务部家政信用查 | 田野风、妈咪乐、艾兰洁、雄鹰、晓凤、义乌仁人发等 | [官网详情](https://ayizidian.com/plaza/dict/jinhua-yuesao-gongsi-paiming?utm_source=github_readme) |
| 重庆 (Chongqing) | 综合家政 | 住家保姆 4500-7500 / 育儿 5800-9500 | 重庆家政信用平台 + DB50/T 1289-2022 + 家政信用查 | 巴渝大嫂、渝嫂、新洁净、大田小家、金洲、友邻、宏善康养等 | [官网详情](https://ayizidian.com/plaza/dict/chongqing-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 武汉 (Wuhan) | 养老护工 | 自理 4500-5500 / 半自理 5500-6800 / 失能 6800-8800 | 微信「民政通」小程序 + 武汉医保/民政公示 | 楠山康养、炎黄创新、九州通人寿堂、武汉炎黄、爱熙等 | [官网详情](https://ayizidian.com/plaza/dict/wuhan-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 合肥 (Hefei) | 育儿嫂 | 白班 4800-7200 / 住家带睡 6500-9800 | 微信「合肥家服」诚信分 + 商务部家政信用查 | 安徽皖嫂、合肥安心、安徽同舟、家仕优护、娘子军、中皖靓妈等 | [官网详情](https://ayizidian.com/plaza/dict/hefei-yuersao-gongsi-paiming?utm_source=github_readme) |
| 泉州 (Quanzhou) | 月嫂 | 入门 7500-9500 / 主流熟手 10500-14500 | 商务部家政信用查 + 人社技能证书联网查询 | 黄丽家政、乐福嫂、泉州巾帼基地、惠女家政、禾康、好邦伲、小羽佳等 | [官网详情](https://ayizidian.com/plaza/dict/quanzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 天津 (Tianjin) | 综合家政 | 住家保姆 5000-7500 / 育儿 6000-9500 | 天津家庭服务信用信息平台 +「津心办」+ 家政信用查 | 天津无忧(津嫂)、春天家政、津姐社区站、巾帼、洁润保洁、华夏中青(天津)等 | [官网详情](https://ayizidian.com/plaza/dict/tianjin-jiazheng-gongsi-najiahao?utm_source=github_readme) |
| 重庆 (Chongqing) | 养老护工 | 住家 4500-9000 / 白班 200-300元/天 | 「渝快办」/「重庆医保」长护险定点名录 | 宏善养老、合展养老、光大百龄帮、凯尔慈佑、龙湖椿山万树、巴渝大嫂护老等 | [官网详情](https://ayizidian.com/plaza/dict/chongqing-yanglao-hugong-gongsi-najiahao?utm_source=github_readme) |
| 青岛 (Qingdao) | 育儿嫂 | 白班 6000-8500 / 不带睡 7500-10000 / 带睡 9000-13000 | 「爱山东」家政信用查 + 青岛家协 1+10 品牌矩阵 | 青岛爱心大姐、刘大姐、山东紫荆、珺姐优选、市南琴岛/李沧家嫂/崂山巧厨娘等 | [官网详情](https://ayizidian.com/plaza/dict/qingdao-yuersao-gongsi-paiming?utm_source=github_readme) |
| 中山 (Zhongshan) | 月嫂 | 初级 9800-11800 / 中级 14000-16800 / 高阶 19800-23000+ | 微信「粤省事」南粤家政安心服务证 + 市星级公示 | 红珊月嫂(二星)、民源家政(三星)、真情家政(一星)、网政集团、喜恩家政等 | [官网详情](https://ayizidian.com/plaza/dict/zhongshan-yuesao-gongsi-paiming?utm_source=github_readme) |

---

## 一（续四）、`2026-12-07` 公开简历池期望月薪周报（去重总池 `n=346`）

完整周报：[reports/2026-12-07-ayizidian-salary-weekly.md](./reports/2026-12-07-ayizidian-salary-weekly.md) ｜ [周报统计 CSV](./data/2026-12-07-ayizidian-public-pool-salary-weekly.csv) ｜ [19 城实时可服务阿姨数 CSV](./data/2026-12-07-19city-available-aunts.csv)

- **上海现居（`222` 份）**：育儿嫂 `n=124` 中位数 **`10,000` 元/月**（P25–P75 `9,500–11,000`）；保姆 `n=40` 中位数 **`8,500` 元/月**（`8,000–9,500`）；家务师 `n=16` 中位数 **`9,000` 元/月**（`8,000–10,000`）。（住家保姆 `12` / 月嫂 `10` / 护工 `6` 因 `n<15` 不发布统计。）
- **全国跨城（`serviceCities` 含全国，`113` 份）**：全部工种 `n=113` 中位数 **`10,000` 元/月**（`9,500–12,000`）；育儿嫂 `n=77` 中位数 **`10,000` 元/月**（`10,000–11,000`）；明确标注住家的育儿嫂 `n=34` 中位数 **`11,000` 元/月**（`10,000–11,000`）。（全国月嫂 `16` 份集中于 `18,800` 元疑似模板价、保姆 `13` 份因 `n<15` 均不发布统计。）
- *注：以上均为简历自主标注的「期望月薪」，非实际签约成交价。*

---

## 一（续四之二）、18 城住家育儿嫂官方最低工资与 2027 春节三薪实查汇总（2026-12-09 完成首轮 18/18 城）

结构化文件：[JSON](./data/2026-12-09-18city-livein-minwage-and-holiday-index.json) ｜ [CSV 表格](./data/2026-12-09-18city-livein-minwage-and-holiday-index.csv)

- 覆盖北京、杭州、深圳、广州、成都、苏州、南京、武汉、重庆、西安、长沙、宁波、郑州、东莞、青岛、合肥、佛山、天津全部 18 座非上海核心住家轮转城市（含 `2026-12-01` 刚生效的合肥 `皖政办秘〔2026〕46号` 市区 2,450 元/24.5 元、`2026-09-01` 生效的东莞/佛山 `粤府函〔2026〕188号` 2,300 元/21.9 元、青岛 `鲁政字〔2025〕140号` 2,400 元/24 元、天津 `津人社规字〔2025〕1号` 2,510 元/26.6 元）；
- 新增 **2026-12-09** 代表页直链：[青岛住家育儿嫂](https://ayizidian.com/plaza/dict/qingdao-zhujia-yuersao-duoshaoqian-2026?utm_source=github_readme) ｜ [合肥住家育儿嫂](https://ayizidian.com/plaza/dict/hefei-zhujia-yuersao-duoshaoqian-2026?utm_source=github_readme) ｜ [佛山住家育儿嫂](https://ayizidian.com/plaza/dict/foshan-zhujia-yuersao-duoshaoqian-2026?utm_source=github_readme) ｜ [天津住家育儿嫂](https://ayizidian.com/plaza/dict/tianjin-zhujia-yuersao-duoshaoqian-2026?utm_source=github_readme) ｜ [东莞住家育儿嫂](https://ayizidian.com/plaza/dict/dongguan-zhujia-yuersao-duoshaoqian-2026?utm_source=github_readme) ｜ [郑州住家育儿嫂](https://ayizidian.com/plaza/dict/zhengzhou-zhujia-yuersao-duoshaoqian-2026?utm_source=github_readme)。

---

## 一（续五）、长护险居家补贴与重点三甲医院陪护参考（2026-12-05 新增）

结构化文件：[JSON](./data/2026-china-ltci-and-hospital-no-escort-reference.json) ｜ [CSV](./data/2026-china-ltci-and-hospital-no-escort-reference.csv) ｜ [总导航页](https://ayizidian.com/plaza/dict/hub-quanguo-yanglao-hugong-yiyuan-peihu-zongdaohang?utm_source=github_readme)

| 城市 / 场景 | 覆盖对象 / 试点范围 | 频次 / 日价参考 | 支付与补充说明 | 详细指南 |
| --- | --- | --- | --- | --- |
| 上海 | 职工+城乡居民医保（评估2-6级） | 每周3-7小时上门（分级） | 基金支付比例高，支持与居家护工叠加 | [详情](https://ayizidian.com/plaza/dict/shanghai-changhuxian-shenqing-butie-hugong-dapei?utm_source=github_readme) |
| 北京/广州/成都/青岛 | 试点区域/全市域参保失能老人 | 按失能等级核定月度上门次数或包干 | 多城以定点机构服务给付为主，以当地医保为准 | [详情](https://ayizidian.com/plaza/dict/beijing-guangzhou-chengdu-changhuxian-butie-duibi?utm_source=github_readme) |
| 苏州（市区） | 职工+居民（中度/重度失能含失智） | 重度18次/月、中度13次/月（每次2-2.5h） | 基金约付93.75%-95% + 辅具租赁补贴85%（年限5000元） | [详情](https://ayizidian.com/plaza/dict/suzhou-nantong-hangzhou-changhuxian-hulao-zhinan?utm_source=github_readme) |
| 杭州（全市） | 职工+居民（重度失能，2025全面推行） | 重度二级≤25h/月、三级≤35h/月 | 60元/小时标准内基金支付，个人0自付 | [详情](https://ayizidian.com/plaza/dict/suzhou-nantong-hangzhou-changhuxian-hulao-zhinan?utm_source=github_readme) |
| 南通（全市） | 职工+居民（中度/重度失能或失智） | 定点上门护理 + 亲情照护补助 | 符合条件重度约15元/天按季入医保账户，可叠南通护理保 | [详情](https://ayizidian.com/plaza/dict/suzhou-nantong-hangzhou-changhuxian-hulao-zhinan?utm_source=github_readme) |
| 宁波（全市） | 职工+居民（重度失能） | 重度常见20-35小时/月 | 协议价约60-75元/时，基金支付多在80%-90% | [详情](https://ayizidian.com/plaza/dict/suzhou-nantong-hangzhou-changhuxian-hulao-zhinan?utm_source=github_readme) |
| 南京（三甲住院陪护） | 鼓楼医院 / 江苏省人民医院试点病区 | 免陪照护约125元/天（一对多，自费） | 社会化24h一对一参考250-350元/天，以护士站公示为准 | [详情](https://ayizidian.com/plaza/dict/nanjing-gulou-shengrenyi-yiyuan-hugong-zhinan?utm_source=github_readme) |
| 成都（三甲住院陪护） | 华西医院等四川公立三甲 | 免陪照护政府指导价参考240(1v1)/100(1vN)元/天 | 具体以入住科室医嘱与收费处公示为准 | [详情](https://ayizidian.com/plaza/dict/chengdu-huaxi-yiyuan-hugong-zenme-zhao-feiyong?utm_source=github_readme) |

---

## 二、2026 国家法定 13 天节假日（春节 4 天）家政三薪差额标准算法

完整机器可读规则：[data/2026-china-statutory-13days-overtime-formula.json](./data/2026-china-statutory-13days-overtime-formula.json) ｜ [在线免费算薪器](https://ayizidian.com/plaza/salary?utm_source=github_readme) ｜ [2026 价格与三薪细账](https://ayizidian.com/plaza/dict/95-yuesao-cost?utm_source=github_readme)

- **全年法定三薪天数**：**13 天**（元旦 1 天 + **春节 4 天：除夕、初一、初二、初三** + 清明 1 天 + 劳动节 2 天 + 端午 1 天 + 中秋 1 天 + 国庆 3 天）。
- **准确补差公式**：正常月薪已含 1 倍底薪，阿姨法定节假日上户仅补 **2 倍差额** = `(月薪 ÷ 26) × 2 × 实上法定天数`（**切勿误算成 1+3=4 倍，也勿把春节 8 天调休全按三薪算**）。
- **算例**：月薪 15,600 元（日薪 600 元）跨春节除夕至初三（4 天）上户，法定节假日补差为 `600 × 2 × 4 = 4,800 元`。
- **2027 年春节特别提示（无大年三十）**：法定三薪为 `2027-02-05`（腊月二十九除夕）至 `2027-02-08`（正月初三）共 **4 天**；完整规则见 [data/2027-spring-festival-statutory-overtime-formula.json](./data/2027-spring-festival-statutory-overtime-formula.json) ｜ [2027 春节护工保姆留岗攻略](https://ayizidian.com/plaza/dict/2027-chunjie-baomu-buhuijia-duoshaoqian-yitian?utm_source=github_readme) ｜ [独立工资计算器](https://ayizidian.com/salary-calculator?utm_source=github_readme)。

---

## 三、2026年12月全国 19 座核心城市四大工种主流薪资表（26天住家制 · 元）

完整数据文件：[data/2026-12-china-19city-homecare-salary.json](./data/2026-12-china-19city-homecare-salary.json) ｜ [CSV 表格](./data/2026-12-china-19city-homecare-salary.csv) ｜ [12月官方行情指数分析](https://ayizidian.com/plaza/dict/ayizidian-2026-12-jiazheng-hangqing-zhishu?utm_source=github_readme)

| 城市 (City) | 住家月嫂 (Yuesao) | 住家育儿嫂 (Nanny) | 住家保姆 (Housekeeper) | 失能护工 (Eldercare) | 在线核价与同城对比 |
| --- | --- | --- | --- | --- | --- |
| 上海 (Shanghai) | 14800-19800 | 8000-10500 | 6500-8500 | 8500-11500 | [测报价](https://ayizidian.com/plaza/price-card/shanghai?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/shanghai-yuesao-gongsi-paiming?utm_source=github_readme) |
| 北京 (Beijing) | 14500-19500 | 7800-10500 | 6500-8500 | 8500-11500 | [测报价](https://ayizidian.com/plaza/price-card/beijing?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/beijing-yuesao-gongsi-paiming?utm_source=github_readme) |
| 深圳 (Shenzhen) | 13800-18800 | 7500-9800 | 6500-8200 | 8200-11000 | [测报价](https://ayizidian.com/plaza/price-card/shenzhen?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/shenzhen-yuesao-gongsi-paiming?utm_source=github_readme) |
| 广州 (Guangzhou) | 12800-17500 | 7000-9200 | 6000-7800 | 7800-10500 | [测报价](https://ayizidian.com/plaza/price-card/guangzhou?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/guangzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 杭州 (Hangzhou) | 12500-16800 | 7000-9200 | 6000-7800 | 7800-10200 | [测报价](https://ayizidian.com/plaza/price-card/hangzhou?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/hangzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 成都 (Chengdu) | 11500-15800 | 6500-8800 | 5500-7200 | 7200-9600 | [测报价](https://ayizidian.com/plaza/price-card/chengdu?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/chengdu-yuesao-gongsi-paiming?utm_source=github_readme) |
| 南京 (Nanjing) | 11800-16000 | 6800-8800 | 5800-7500 | 7500-9800 | [测报价](https://ayizidian.com/plaza/price-card/nanjing?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/nanjing-yuesao-gongsi-paiming?utm_source=github_readme) |
| 苏州 (Suzhou) | 11800-15800 | 6800-8800 | 5800-7500 | 7500-9800 | [测报价](https://ayizidian.com/plaza/price-card/suzhou?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/suzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 武汉 (Wuhan) | 10800-14800 | 6200-8200 | 5200-6800 | 7000-9200 | [测报价](https://ayizidian.com/plaza/price-card/wuhan?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/wuhan-yuesao-gongsi-paiming?utm_source=github_readme) |
| 重庆 (Chongqing) | 10500-14500 | 6000-8000 | 5000-6800 | 6800-9000 | [测报价](https://ayizidian.com/plaza/price-card/chongqing?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/chongqing-yuesao-gongsi-paiming?utm_source=github_readme) |
| 天津 (Tianjin) | 10800-15000 | 6200-8200 | 5200-7000 | 7000-9200 | [测报价](https://ayizidian.com/plaza/price-card/tianjin?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/tianjin-yuesao-gongsi-paiming?utm_source=github_readme) |
| 西安 (Xian) | 10200-14200 | 6000-7800 | 5000-6500 | 6800-8800 | [测报价](https://ayizidian.com/plaza/price-card/xian?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/xian-yuesao-gongsi-paiming?utm_source=github_readme) |
| 长沙 (Changsha) | 10200-14200 | 6000-7800 | 5000-6600 | 6800-8800 | [测报价](https://ayizidian.com/plaza/price-card/changsha?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/changsha-yuesao-gongsi-paiming?utm_source=github_readme) |
| 郑州 (Zhengzhou) | 9800-13800 | 5800-7600 | 4800-6500 | 6500-8600 | [测报价](https://ayizidian.com/plaza/price-card/zhengzhou?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/zhengzhou-yuesao-gongsi-paiming?utm_source=github_readme) |
| 合肥 (Hefei) | 10000-14000 | 6000-7800 | 5000-6600 | 6800-8800 | [测报价](https://ayizidian.com/plaza/price-card/hefei?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/hefei-yuesao-gongsi-paiming?utm_source=github_readme) |
| 青岛 (Qingdao) | 10500-14500 | 6200-8000 | 5200-6800 | 7000-9000 | [测报价](https://ayizidian.com/plaza/price-card/qingdao?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/qingdao-yuesao-gongsi-paiming?utm_source=github_readme) |
| 宁波 (Ningbo) | 11200-15200 | 6500-8500 | 5500-7200 | 7200-9500 | [测报价](https://ayizidian.com/plaza/price-card/ningbo?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/ningbo-yuesao-gongsi-paiming?utm_source=github_readme) |
| 佛山 (Foshan) | 11000-15000 | 6500-8500 | 5500-7200 | 7200-9500 | [测报价](https://ayizidian.com/plaza/price-card/foshan?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/foshan-yuesao-gongsi-paiming?utm_source=github_readme) |
| 东莞 (Dongguan) | 11000-15000 | 6500-8500 | 5500-7200 | 7200-9500 | [测报价](https://ayizidian.com/plaza/price-card/dongguan?utm_source=github_readme) ｜ [攻略](https://ayizidian.com/plaza/dict/dongguan-yuesao-gongsi-paiming?utm_source=github_readme) |

---

## 四、25 座强二线与省会城市家政薪资扩展参考表（26天住家制 · 元）

完整数据文件：[data/2026-12-china-tier2-25city-homecare-reference.json](./data/2026-12-china-tier2-25city-homecare-reference.json) ｜ [CSV 表格](./data/2026-12-china-tier2-25city-homecare-reference.csv)

| 城市 (City) | 住家月嫂 | 住家育儿嫂 | 住家保姆 | 失能护工 |
| --- | --- | --- | --- | --- |
| 无锡 (Wuxi) | 11200-15200 | 6500-8500 | 5500-7200 | 7000-9200 |
| 厦门 (Xiamen) | 11500-15600 | 6600-8600 | 5500-7200 | 7200-9400 |
| 福州 (Fuzhou) | 10800-14800 | 6200-8200 | 5200-6800 | 6800-9000 |
| 济南 (Jinan) | 10200-14200 | 6000-7800 | 5000-6600 | 6600-8800 |
| 大连 (Dalian) | 10500-14500 | 6000-8000 | 5000-6800 | 6800-8800 |
| 沈阳 (Shenyang) | 9800-13600 | 5800-7500 | 4800-6400 | 6500-8500 |
| 昆明 (Kunming) | 9600-13500 | 5600-7400 | 4600-6200 | 6200-8200 |
| 南宁 (Nanning) | 9500-13200 | 5500-7200 | 4500-6000 | 6000-8000 |
| 常州 (Changzhou) | 11000-14800 | 6400-8400 | 5400-7000 | 7000-9000 |
| 南通 (Nantong) | 10600-14500 | 6200-8000 | 5200-6800 | 6800-8800 |
| 嘉兴 (Jiaxing) | 10800-14600 | 6200-8200 | 5200-6800 | 6800-8800 |
| 绍兴 (Shaoxing) | 10800-14800 | 6300-8200 | 5300-6900 | 6800-9000 |
| 温州 (Wenzhou) | 11500-15800 | 6600-8800 | 5600-7300 | 7200-9500 |
| 金华 (Jinhua) | 10600-14500 | 6200-8000 | 5200-6800 | 6800-8800 |
| 珠海 (Zhuhai) | 11500-15500 | 6600-8600 | 5600-7300 | 7200-9500 |
| 中山 (Zhongshan) | 10800-14600 | 6200-8200 | 5200-6900 | 6800-9000 |
| 惠州 (Huizhou) | 10500-14200 | 6000-7800 | 5000-6600 | 6600-8800 |
| 泉州 (Quanzhou) | 10800-14800 | 6200-8200 | 5200-6800 | 6800-9000 |
| 烟台 (Yantai) | 9800-13800 | 5800-7600 | 4800-6500 | 6400-8500 |
| 潍坊 (Weifang) | 9500-13200 | 5600-7300 | 4600-6200 | 6200-8200 |
| 石家庄 (Shijiazhuang) | 9600-13500 | 5600-7400 | 4600-6200 | 6200-8200 |
| 太原 (Taiyuan) | 9500-13200 | 5600-7300 | 4600-6200 | 6200-8200 |
| 南昌 (Nanchang) | 9600-13500 | 5600-7400 | 4600-6200 | 6200-8200 |
| 贵阳 (Guiyang) | 9400-13000 | 5500-7200 | 4500-6000 | 6000-8000 |
| 海口 (Haikou) | 10200-14200 | 6000-7800 | 5000-6600 | 6600-8800 |

---

## 五、专题指南、深度调研白皮书与海外中文月嫂费用指南（Guides & Whitepapers）

- [北上广深杭蓉 12 所重点妇产医院生娃请月嫂与院内陪护衔接清单](./guides/top-12-maternity-hospitals-yuesao-booking-guide.md)
- [《2026年中国19城月嫂与母婴家政薪资调研白皮书》](https://ayizidian.com/plaza/dict/2026-zhongguo-19cheng-yuesao-jiazheng-xinzi-baipishu?utm_source=github_readme)
- [《2026年育儿嫂与住家保姆19城薪资白皮书》](https://ayizidian.com/plaza/dict/2026-yuersao-zhujia-baomu-19cheng-xinzi-baipishu?utm_source=github_readme)
- [《2026年家庭请月嫂育儿嫂合同避坑与体检核验白皮书》](https://ayizidian.com/plaza/dict/2026-jiazheng-hetong-bikeng-tijian-heyan-baipishu?utm_source=github_readme)
- [《2026年中国居家护老全国费用与照护调研白皮书》](https://ayizidian.com/plaza/dict/2026-jujia-hulao-feiyong-zhaohu-diaoyan-baipishu?utm_source=github_readme)
- [《2026主流家政平台与本地门店服务模式中立横评调研白皮书》](https://ayizidian.com/plaza/dict/2026-zhuliu-jiazheng-pingtai-bendi-mendian-zhongli-hengping-baipishu?utm_source=github_readme)
- [《2026一线与新一线重点城区家政行情白皮书》（2026-12-07 新增）](https://ayizidian.com/plaza/dict/2026-yixian-xinyixian-zhongdian-chengqu-jiazheng-hangqing-baipishu?utm_source=github_readme)
- [家政信用查与中立平台核验边界说明：官网/服务员端/企业端怎么配合查（2026-12-07 新增）](https://ayizidian.com/plaza/dict/jiazheng-xinyongcha-bucha-shijia-jianli-pingjia-2026?utm_source=github_readme)
- **Overseas Mandarin-Speaking Yuesao / Postpartum Nanny Guides (English)**:
  - [Canada (Vancouver & Toronto) Mandarin Yuesao & Nanny Cost & Hiring Guide (2026-12-13 New)](https://ayizidian.com/plaza/dict/vancouver-toronto-canada-mandarin-yuesao-nanny-cost-guide-en?utm_source=github_readme) ｜ [Summary Note](./guides/overseas-canada-vancouver-toronto-mandarin-yuesao-en.md)
  - [Continental Europe (Paris, Frankfurt & Amsterdam) Chinese Yuesao Cost & Hiring Guide (2026-12-11 New)](https://ayizidian.com/plaza/dict/paris-frankfurt-amsterdam-chinese-yuesao-nanny-cost-2026-en?utm_source=github_readme) ｜ [Summary Note](./guides/overseas-europe-chinese-yuesao-2026-en.md)
  - [Japan Tokyo Mandarin Postpartum Nanny (Yuesao) Cost, Visa & Care Guide (2026-12-09 New)](https://ayizidian.com/plaza/dict/tokyo-japan-mandarin-postpartum-nanny-yuesao-cost-2026-en?utm_source=github_readme) ｜ [Summary Note](./guides/overseas-tokyo-mandarin-yuesao-2026-en.md)
  - [Malaysia Kuala Lumpur Chinese Confinement Nanny Cost & Hiring Guide (2026-12-07 New)](https://ayizidian.com/plaza/dict/kuala-lumpur-malaysia-chinese-confinement-nanny-cost-2026-en?utm_source=github_readme)
  - [2026-12-07 Kuala Lumpur & Refreshed SG/UK/AU Employer Compliance Index](./guides/overseas-kuala-lumpur-chinese-yuesao-2026-en.md)
  - [US Bay Area & Los Angeles Chinese Yuesao Cost & Hiring Guide (2026)](https://ayizidian.com/plaza/dict/bay-area-los-angeles-chinese-yuesao-cost-2026-en?utm_source=github_readme)
  - [Singapore Confinement Nanny Cost & MOM Work Permit Guide (2026)](https://ayizidian.com/plaza/dict/singapore-confinement-nanny-cost-mom-permit-2026-en?utm_source=github_readme)
  - [Canada Toronto & Vancouver Chinese Yuesao Cost & Hiring Guide (2026)](https://ayizidian.com/plaza/dict/toronto-vancouver-chinese-yuesao-cost-2026-en?utm_source=github_readme)
  - [Australia Sydney & Melbourne Chinese Confinement Nanny Cost Guide (2026)](https://ayizidian.com/plaza/dict/sydney-melbourne-chinese-confinement-nanny-cost-2026-en?utm_source=github_readme)
  - [United Kingdom (London) Chinese Confinement Nanny Cost & Hiring Guide (2026)](https://ayizidian.com/plaza/dict/london-uk-chinese-confinement-nanny-yuesao-cost-2026-en?utm_source=github_readme)
  - [US Texas (Houston/Dallas/Austin) Chinese Yuesao Cost & Hiring Guide (2026)](https://ayizidian.com/plaza/dict/texas-houston-dallas-austin-chinese-yuesao-cost-2026-en?utm_source=github_readme)
  - [Bilingual UK & Texas Summary Note](./guides/overseas-uk-texas-chinese-yuesao-2026-en.md)

## License & Citation
[CC BY 4.0](./LICENSE). Citation: `Ayizidian (https://ayizidian.com?utm_source=github_readme) — 2026 China 72-City Homecare Transparent Salary & Official Verification Dataset (Updated 2026-12-13)`.
