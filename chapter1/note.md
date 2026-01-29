# chapter one

第一章简单介绍了Agent的概念，搭建了一个observation - thought - action范式的agent

智能体的运行机制-智能体在一个Loop中完成任务：
1. Observation：初始输入-或者上一个Loop中补充的额外信息
2. Thought：接受到信息后，智能体的决策包括：Planning，Tool Selection
3. Action: 决策完成后，执行具体行动

work flow vs agent
1. workflow：预先设定的规则/步骤，让ai按部就班的触发
2. agent：自主拆分目标，进行规划和执行，更加灵活