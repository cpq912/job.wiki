# 项目
开发图片识别智能体，用langgraph框架，增加了经验，论文两个类型，增加google search检索论文，增加前端页面demo，修改了信息提取时输出格式的prompt更加稳定

学习快速推理的fastattention（优化大规模计算的读写）， kv缓存（只计算最新token的KQV），paged attention（通过分页管理kv缓存，节省内存），grouped query attention（一组多头attention中共用KV，只保持独立的Q，降低了存储空间）

# 算法
贪心算法，一组数列，每个数字表示可以前进的步数，能否到达最后的位置，思路是记住每个位置能到达的最大的位置，如果遍历的时候超过了最大位置，那就不可行