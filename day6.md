# 项目
1.拆解graphrag的实施过程，实现里用llm挖掘文本三元组，然后将三元组存储为neo4j的部分。   
2.详细分析graphrag的三元组生成过程，设计了根据给出的文本内容自动prompt优化， 会分模块生成persona（专家类型），entity_type（领域实体类型），fewshot example    
有很多复杂的抽取优化手段，比如查漏检测，关系强度过滤，source和target区分    
格式设计严谨，有很多deliminator来控制，很多example，这么长的prompt能有效识别吗？    
3.分析graphrag的三元组查询过程，先提取问题的三元组，然后查询KG的实体，生成子图，再遍历子图生成实体的路径描述作为context    
4.实现提取问题中实体后转cypher查询出相关实体的路径（目前问题是问题的实体可能和知识图谱的实体不对应，实体可不可以meta类型，还有关系可能也需要体现，这样匹配可能更完整）   





