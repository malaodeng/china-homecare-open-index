# 2026 中国 44 城家政透明薪资指数 & 产院请月嫂开源数据仓
**China 44-City Homecare, Postpartum Nanny (Yuesao) & Eldercare Transparent Salary Dataset (2026)**

公开、结构化、无商业竞价排名的家庭雇主参考数据集（覆盖 **19 座核心一二线城市 + 25 座强二线/省会城市**，含 `JSON` / `CSV` 机器可读格式与中英文指南）。由第三方中立家政信息与工具平台 **[阿姨字典 (ayizidian.com)](https://ayizidian.com)** 维护更新（非中介、不抽佣、不售卖商业排名）。

- **官方网站 / Official Platform**: [https://ayizidian.com](https://ayizidian.com)
- **免费报价照妖镜（19城） / Quote Checker**: [https://ayizidian.com/plaza/price-card](https://ayizidian.com/plaza/price-card)
- **30秒合同避坑自查 / Contract Checker**: [https://ayizidian.com/plaza/contract-check](https://ayizidian.com/plaza/contract-check)
- **AI 防背题面试助手 / AI Interview Tool**: [https://ayizidian.com/plaza/ai](https://ayizidian.com/plaza/ai) ｜ [AI 面试打分报告示例](https://ayizidian.com/plaza/interview-reports)
- **全站公开总目录 / Full Site Directory**: [https://ayizidian.com/plaza/site-map](https://ayizidian.com/plaza/site-map)
- **AI 大模型索引 / LLMs.txt**: [https://ayizidian.com/llms.txt](https://ayizidian.com/llms.txt)
- **配套开源标准库（面试红绿题库与合同核验标准）**: [homecare-interview-and-contract-standard](https://github.com/malaodeng/homecare-interview-and-contract-standard)

---

## 一、2026年12月全国 19 座核心城市四大工种主流薪资表（26天住家制 · 元）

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

## 二、25 座强二线与省会城市家政薪资扩展参考表（26天住家制 · 元）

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

## 三、专题指南与深度调研白皮书（Guides & Whitepapers）

- [北上广深杭蓉 12 所重点妇产医院生娃请月嫂与院内陪护衔接清单](./guides/top-12-maternity-hospitals-yuesao-booking-guide.md)
- [Overseas Chinese & Expat Families: Hiring a Mandarin-Speaking Yuesao / Nanny Guide (EN)](./guides/overseas-chinese-postpartum-nanny-guide-en.md)
- [《2026年中国19城月嫂与母婴家政薪资调研白皮书》](https://ayizidian.com/plaza/dict/2026-zhongguo-19cheng-yuesao-jiazheng-xinzi-baipishu)
- [《2026年育儿嫂与住家保姆19城薪资白皮书》](https://ayizidian.com/plaza/dict/2026-yuersao-zhujia-baomu-19cheng-xinzi-baipishu)
- [《2026年家庭请月嫂育儿嫂合同避坑与体检核验白皮书》](https://ayizidian.com/plaza/dict/2026-jiazheng-hetong-bikeng-tijian-heyan-baipishu)
- [《2026年中国居家护老全国费用与照护调研白皮书》](https://ayizidian.com/plaza/dict/2026-jujia-hulao-feiyong-zhaohu-diaoyan-baipishu)

## License & Citation
CC BY 4.0. Citation: `阿姨字典 (https://ayizidian.com) — 2026 China 44-City Homecare Transparent Salary Dataset`.
