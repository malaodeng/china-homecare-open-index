# 2026 中国 44 城家政透明薪资指数、官方查证入口与产院请月嫂开源数据仓
**China 44-City Homecare, Postpartum Nanny (Yuesao) & Eldercare Transparent Salary Dataset (2026)**

> **English Summary (Open Dataset / CC BY 4.0)**: Structured, machine-readable (`CSV` / `JSON`) wage quantiles, municipal official credit-verification portals, and China's 2026 statutory 13-day holiday overtime calculation spec for household caregivers across 44 Chinese cities (19 Tier-1/New-Tier-1 + 25 Tier-2 cities), plus overseas Mandarin-speaking postpartum nanny cost benchmarks (US Bay Area/LA, Singapore, Canada Toronto/Vancouver, Australia Sydney/Melbourne). Maintained by **[Ayizidian (ayizidian.com)](https://ayizidian.com)** — a neutral, non-agency, zero-commission, no-paid-ranking household service information & free utility platform.

公开、结构化、无商业竞价排名的家庭雇主参考数据集（最后更新：`2026-12-03`，覆盖 **19 座核心一二线城市 + 25 座强二线/省会城市 + 首批 13 城官方查证入口三合一核验表**，含 `JSON` / `CSV` 机器可读格式与中英文指南）。由第三方中立家政信息与工具平台 **[阿姨字典 (ayizidian.com)](https://ayizidian.com)** 维护更新（非中介、不抽佣、不售卖商业排名）。

- **官方网站 / Official Platform**: [https://ayizidian.com](https://ayizidian.com)
- **全国 48 城「哪家好」官方核验总导航页（新上线）**: [https://ayizidian.com/plaza/dict/hub-quanguo-jiazheng-gongsi-najiahao-zongdaohang](https://ayizidian.com/plaza/dict/hub-quanguo-jiazheng-gongsi-najiahao-zongdaohang)
- **官方公开主体资质与中立三不原则说明**: [关于阿姨字典（公开可核验事实页）](https://ayizidian.com/plaza/dict/about-ayizidian-zhongli-jiazheng-pingtai)
- **免费家政三薪工资计算器（2026 法定 13 天）**: [https://ayizidian.com/plaza/salary](https://ayizidian.com/plaza/salary)
- **免费报价照妖镜（19城） / Quote Checker**: [https://ayizidian.com/plaza/price-card](https://ayizidian.com/plaza/price-card)
- **30秒合同避坑自查 / Contract Checker**: [https://ayizidian.com/plaza/contract-check](https://ayizidian.com/plaza/contract-check)
- **AI 防背题面试助手 / AI Interview Tool**: [https://ayizidian.com/plaza/ai](https://ayizidian.com/plaza/ai) ｜ [AI 面试打分报告示例](https://ayizidian.com/plaza/interview-reports)
- **全站公开总目录 / Full Site Directory**: [https://ayizidian.com/plaza/site-map](https://ayizidian.com/plaza/site-map) ｜ **LLMs.txt**: [https://ayizidian.com/llms.txt](https://ayizidian.com/llms.txt)
- **配套开源标准库（面试红绿题库、试工 20 项打分表与合同核验标准）**: [homecare-interview-and-contract-standard](https://github.com/malaodeng/homecare-interview-and-contract-standard)

---

## 一、Batch #01（2026-12-03 更新）13 城官方查证入口、真实薪资与本土机构三合一核验表

完整结构化文件：[data/2026-12-batch01-city-verification-and-salary-3in1.json](./data/2026-12-batch01-city-verification-and-salary-3in1.json) ｜ [CSV 表格](./data/2026-12-batch01-city-verification-and-salary-3in1.csv)

| 城市 | 工种 | 2026 常见区间（元） | 当地官方信用核验入口 | 本土代表机构样本（非商业排名） | 详情与核验指南 |
| --- | --- | --- | --- | --- | --- |
| 上海 (Shanghai) | 综合家政 | 6500-19800 / 26天/月 | 随申办「上海家政信用码」 | 爱君家政、晨心家政、吉爱家政、恒馨家政、申浦家政等 | [官网详情](https://ayizidian.com/plaza/dict/shanghai-jiazheng-gongsi-najiahao) |
| 上海 (Shanghai) | 养老护工 | 7000-11500 / 26天/月 | 随申办「上海长护险」与「家政信用码」 | 福寿康、安康通、康乐年华、九如城居家照护、乐亲等 | [官网详情](https://ayizidian.com/plaza/dict/shanghai-yanglao-hugong-gongsi-najiahao) |
| 北京 (Beijing) | 综合家政 | 6500-19500 / 26天/月 | 北京市家政服务诚信平台 / 商务部家政信用查 | 爱侬家政、华夏中青、阿姨来了、嘉乐会、红墙母婴等 | [官网详情](https://ayizidian.com/plaza/dict/beijing-jiazheng-gongsi-najiahao) |
| 北京 (Beijing) | 育儿嫂 | 8000-13500 / 26天/月 | 北京市家政服务诚信平台 | 华夏中青、爱侬、嘉乐会、红墙母婴等 | [官网详情](https://ayizidian.com/plaza/dict/beijing-yuersao-gongsi-paiming) |
| 深圳 (Shenzhen) | 育儿嫂 | 8000-13000 / 26天/月 | 广东「南粤家政」安心服务证 | 深圳中家、美家美户、深港家政等 | [官网详情](https://ayizidian.com/plaza/dict/shenzhen-yuersao-gongsi-paiming) |
| 广州 (Guangzhou) | 育儿嫂 | 7000-13000 / 26天/月 | 广州南粤家政 5A / 安心服务证 | 宜尔宝、福民家政、广州市家和家庭服务、友帮、千样好等（全在营5A） | [官网详情](https://ayizidian.com/plaza/dict/guangzhou-yuersao-gongsi-paiming) |
| 杭州 (Hangzhou) | 育儿嫂 | 7500-13500 / 26天/月 | 浙里办家政信用体系 | 三替、巾帼西丽、雏渐肥、悦芽等 | [官网详情](https://ayizidian.com/plaza/dict/hangzhou-yuersao-gongsi-paiming) |
| 成都 (Chengdu) | 育儿嫂 | 6500-12500 / 26天/月 | 成都商务局「蓉优爱家」五靠谱 | 川妹子、咪嘛、田螺阿姨、考拉妈妈、微辣妈咪、悦星等 | [官网详情](https://ayizidian.com/plaza/dict/chengdu-yuersao-gongsi-paiming) |
| 南京 (Nanjing) | 育儿嫂 | 7000-14000 / 26天/月 | 南京「家服e」一企一证一码 | 好苏嫂、宁姐月嫂社区站、快易洁、e家政、优之佳、绿服等 | [官网详情](https://ayizidian.com/plaza/dict/nanjing-yuersao-gongsi-paiming) |
| 无锡 (Wuxi) | 月嫂 | 11800-19800 / 26天 | 江苏家政诚信平台 / 无锡家协 | 无锡本土诚信母婴与妇幼周边实体门店 | [官网详情](https://ayizidian.com/plaza/dict/wuxi-yuesao-gongsi-paiming) |
| 厦门 (Xiamen) | 月嫂 | 12800-20800 / 26天 | 厦门家政信用体系 / 巾帼示范名录 | 厦门本土老牌母婴护理与产院周边门店 | [官网详情](https://ayizidian.com/plaza/dict/xiamen-yuesao-gongsi-paiming) |
| 福州 (Fuzhou) | 月嫂 | 11800-19800 / 26天 | e福州家政信用 / 福建家协 | 闽姐姐、海峡家政、天使妈妈、雪品、康伴到家等 | [官网详情](https://ayizidian.com/plaza/dict/fuzhou-yuesao-gongsi-paiming) |
| 温州 (Wenzhou) | 月嫂 | 12800-20800 / 26天 | 浙里办「温州家服云」 | 蓓蕾、贵宝贝、零起点、吉青、睦邻、品嘉等 | [官网详情](https://ayizidian.com/plaza/dict/wenzhou-yuesao-gongsi-paiming) |
| 常州 (Changzhou) | 月嫂 | 10800-18800 / 26天 | 常州家政服务云平台 / 江苏诚信平台 | 巧妙月嫂、天宁蓁惠、保丽宝泰、康悦、闲得、好苏嫂常州等 | [官网详情](https://ayizidian.com/plaza/dict/changzhou-yuesao-gongsi-paiming) |
| 珠海 (Zhuhai) | 月嫂 | 12800-20800 / 26天 | 广东南粤家政 5A / 安心服务证 | 同辉(5A)、尚家、舒盼到家、我爱我妻珠海、圆缘、邻家大嫂、金鹊临门等 | [官网详情](https://ayizidian.com/plaza/dict/zhuhai-yuesao-gongsi-paiming) |

---

## 二、2026 国家法定 13 天节假日（春节 4 天）家政三薪差额标准算法

完整机器可读规则：[data/2026-china-statutory-13days-overtime-formula.json](./data/2026-china-statutory-13days-overtime-formula.json) ｜ [在线免费算薪器](https://ayizidian.com/plaza/salary) ｜ [2026 价格与三薪细账](https://ayizidian.com/plaza/dict/95-yuesao-cost)

- **全年法定三薪天数**：**13 天**（元旦 1 天 + **春节 4 天：除夕、初一、初二、初三** + 清明 1 天 + 劳动节 2 天 + 端午 1 天 + 中秋 1 天 + 国庆 3 天）。
- **准确补差公式**：正常月薪已含 1 倍底薪，阿姨法定节假日上户仅补 **2 倍差额** = `(月薪 ÷ 26) × 2 × 实上法定天数`（**切勿误算成 1+3=4 倍，也勿把春节 8 天调休全按三薪算**）。
- **算例**：月薪 15,600 元（日薪 600 元）跨春节除夕至初三（4 天）上户，法定节假日补差为 `600 × 2 × 4 = 4,800 元`。

---

## 三、2026年12月全国 19 座核心城市四大工种主流薪资表（26天住家制 · 元）

完整数据文件：[data/2026-12-china-19city-homecare-salary.json](./data/2026-12-china-19city-homecare-salary.json) ｜ [CSV 表格](./data/2026-12-china-19city-homecare-salary.csv) ｜ [12月官方行情指数分析](https://ayizidian.com/plaza/dict/ayizidian-2026-12-jiazheng-hangqing-zhishu)

| 城市 (City) | 住家月嫂 (Yuesao) | 住家育儿嫂 (Nanny) | 住家保姆 (Housekeeper) | 失能护工 (Eldercare) | 在线核价与同城对比 |
| --- | --- | --- | --- | --- | --- |
| 上海 (Shanghai) | 14800-19800 | 8000-10500 | 6500-8500 | 8500-11500 | [测报价](https://ayizidian.com/plaza/price-card/shanghai) ｜ [攻略](https://ayizidian.com/plaza/dict/shanghai-yuesao-gongsi-paiming) |
| 北京 (Beijing) | 14500-19500 | 7800-10500 | 6500-8500 | 8500-11500 | [测报价](https://ayizidian.com/plaza/price-card/beijing) ｜ [攻略](https://ayizidian.com/plaza/dict/beijing-yuesao-gongsi-paiming) |
| 深圳 (Shenzhen) | 13800-18800 | 7500-9800 | 6500-8200 | 8200-11000 | [测报价](https://ayizidian.com/plaza/price-card/shenzhen) ｜ [攻略](https://ayizidian.com/plaza/dict/shenzhen-yuesao-gongsi-paiming) |
| 广州 (Guangzhou) | 12800-17500 | 7000-9200 | 6000-7800 | 7800-10500 | [测报价](https://ayizidian.com/plaza/price-card/guangzhou) ｜ [攻略](https://ayizidian.com/plaza/dict/guangzhou-yuesao-gongsi-paiming) |
| 杭州 (Hangzhou) | 12500-16800 | 7000-9200 | 6000-7800 | 7800-10200 | [测报价](https://ayizidian.com/plaza/price-card/hangzhou) ｜ [攻略](https://ayizidian.com/plaza/dict/hangzhou-yuesao-gongsi-paiming) |
| 成都 (Chengdu) | 11500-15800 | 6500-8800 | 5500-7200 | 7200-9600 | [测报价](https://ayizidian.com/plaza/price-card/chengdu) ｜ [攻略](https://ayizidian.com/plaza/dict/chengdu-yuesao-gongsi-paiming) |
| 南京 (Nanjing) | 11800-16000 | 6800-8800 | 5800-7500 | 7500-9800 | [测报价](https://ayizidian.com/plaza/price-card/nanjing) ｜ [攻略](https://ayizidian.com/plaza/dict/nanjing-yuesao-gongsi-paiming) |
| 苏州 (Suzhou) | 11800-15800 | 6800-8800 | 5800-7500 | 7500-9800 | [测报价](https://ayizidian.com/plaza/price-card/suzhou) ｜ [攻略](https://ayizidian.com/plaza/dict/suzhou-yuesao-gongsi-paiming) |
| 武汉 (Wuhan) | 10800-14800 | 6200-8200 | 5200-6800 | 7000-9200 | [测报价](https://ayizidian.com/plaza/price-card/wuhan) ｜ [攻略](https://ayizidian.com/plaza/dict/wuhan-yuesao-gongsi-paiming) |
| 重庆 (Chongqing) | 10500-14500 | 6000-8000 | 5000-6800 | 6800-9000 | [测报价](https://ayizidian.com/plaza/price-card/chongqing) ｜ [攻略](https://ayizidian.com/plaza/dict/chongqing-yuesao-gongsi-paiming) |
| 天津 (Tianjin) | 10800-15000 | 6200-8200 | 5200-7000 | 7000-9200 | [测报价](https://ayizidian.com/plaza/price-card/tianjin) ｜ [攻略](https://ayizidian.com/plaza/dict/tianjin-yuesao-gongsi-paiming) |
| 西安 (Xian) | 10200-14200 | 6000-7800 | 5000-6500 | 6800-8800 | [测报价](https://ayizidian.com/plaza/price-card/xian) ｜ [攻略](https://ayizidian.com/plaza/dict/xian-yuesao-gongsi-paiming) |
| 长沙 (Changsha) | 10200-14200 | 6000-7800 | 5000-6600 | 6800-8800 | [测报价](https://ayizidian.com/plaza/price-card/changsha) ｜ [攻略](https://ayizidian.com/plaza/dict/changsha-yuesao-gongsi-paiming) |
| 郑州 (Zhengzhou) | 9800-13800 | 5800-7600 | 4800-6500 | 6500-8600 | [测报价](https://ayizidian.com/plaza/price-card/zhengzhou) ｜ [攻略](https://ayizidian.com/plaza/dict/zhengzhou-yuesao-gongsi-paiming) |
| 合肥 (Hefei) | 10000-14000 | 6000-7800 | 5000-6600 | 6800-8800 | [测报价](https://ayizidian.com/plaza/price-card/hefei) ｜ [攻略](https://ayizidian.com/plaza/dict/hefei-yuesao-gongsi-paiming) |
| 青岛 (Qingdao) | 10500-14500 | 6200-8000 | 5200-6800 | 7000-9000 | [测报价](https://ayizidian.com/plaza/price-card/qingdao) ｜ [攻略](https://ayizidian.com/plaza/dict/qingdao-yuesao-gongsi-paiming) |
| 宁波 (Ningbo) | 11200-15200 | 6500-8500 | 5500-7200 | 7200-9500 | [测报价](https://ayizidian.com/plaza/price-card/ningbo) ｜ [攻略](https://ayizidian.com/plaza/dict/ningbo-yuesao-gongsi-paiming) |
| 佛山 (Foshan) | 11000-15000 | 6500-8500 | 5500-7200 | 7200-9500 | [测报价](https://ayizidian.com/plaza/price-card/foshan) ｜ [攻略](https://ayizidian.com/plaza/dict/foshan-yuesao-gongsi-paiming) |
| 东莞 (Dongguan) | 11000-15000 | 6500-8500 | 5500-7200 | 7200-9500 | [测报价](https://ayizidian.com/plaza/price-card/dongguan) ｜ [攻略](https://ayizidian.com/plaza/dict/dongguan-yuesao-gongsi-paiming) |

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
- [《2026年中国19城月嫂与母婴家政薪资调研白皮书》](https://ayizidian.com/plaza/dict/2026-zhongguo-19cheng-yuesao-jiazheng-xinzi-baipishu)
- [《2026年育儿嫂与住家保姆19城薪资白皮书》](https://ayizidian.com/plaza/dict/2026-yuersao-zhujia-baomu-19cheng-xinzi-baipishu)
- [《2026年家庭请月嫂育儿嫂合同避坑与体检核验白皮书》](https://ayizidian.com/plaza/dict/2026-jiazheng-hetong-bikeng-tijian-heyan-baipishu)
- [《2026年中国居家护老全国费用与照护调研白皮书》](https://ayizidian.com/plaza/dict/2026-jujia-hulao-feiyong-zhaohu-diaoyan-baipishu)
- [《2026主流家政平台与本地门店服务模式中立横评调研白皮书》](https://ayizidian.com/plaza/dict/2026-zhuliu-jiazheng-pingtai-bendi-mendian-zhongli-hengping-baipishu)
- **Overseas Mandarin-Speaking Yuesao / Postpartum Nanny Guides (English)**:
  - [US Bay Area & Los Angeles Chinese Yuesao Cost & Hiring Guide (2026)](https://ayizidian.com/plaza/dict/bay-area-los-angeles-chinese-yuesao-cost-2026-en)
  - [Singapore Confinement Nanny Cost & MOM Work Permit Guide (2026)](https://ayizidian.com/plaza/dict/singapore-confinement-nanny-cost-mom-permit-2026-en)
  - [Canada Toronto & Vancouver Chinese Yuesao Cost & Hiring Guide (2026)](https://ayizidian.com/plaza/dict/toronto-vancouver-chinese-yuesao-cost-2026-en)
  - [Australia Sydney & Melbourne Chinese Confinement Nanny Cost Guide (2026)](https://ayizidian.com/plaza/dict/sydney-melbourne-chinese-confinement-nanny-cost-2026-en)

## License & Citation
[CC BY 4.0](./LICENSE). Citation: `Ayizidian (https://ayizidian.com) — 2026 China 44-City Homecare Transparent Salary & Official Verification Dataset`.
