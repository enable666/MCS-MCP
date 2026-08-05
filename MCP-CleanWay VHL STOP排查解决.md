# MCP-CleanWay VHL STOP排查解决

日期：2026-08-05
标签：#MCP HMI操作

## 1. 现象 (What)

- **报错/异常现象**：
  
    - 在 CleanWay 模拟器中投放 VHL（天车）后，小车静止在轨道上，没有像往常一样自动运行（running）。
      
    - 观察 MCP HMI 界面：
      
        - **TSC 状态**：显示 `Auto`（正常）；
          
        - **上层通信**：DummyMCS 与 MCP 连接显示绿色（通信正常）；
          
        - **VC 状态 (Vehicle Controller Status)**：依然显示 `STOP`（异常）。
    
- **发生环境**：
  
    - **上层环境**：DummyMCS 模拟 MCS 系统；
      
    - **仿真环境**：CleanWay 模拟器模拟 Fab 物理轨道；
      
    - **集群环境**：VirtualBox 运行 2 台虚拟机作为 MCP 主备服务器。
      

## 2. 定位与根因 (Why - 思考与排查)

- **排查过程与弯路**：
  
    1. 向 AI 咨询排查思路，获得了关于 CleanWay 暂停状态、模式设置、VHL 报警、任务下发及 Socket 通信等 5 大方向的辅助诊断。
       
    2. **AI 思路的局限性**：AI 提出了“需要启动 VC 服务/将 VC 切为 Start”的概念，但未给出具体在 HMI 界面上的点击路径。
       
    3. **摸索探索**：因对 MCS 状态逻辑和 MCP HMI 的菜单入口不熟悉，通过逐级查找顶级菜单栏，最终在系统控制工具中找到了改变 VC 状态的入口。
    
- **根本原因 (Root Cause)**：
  
    1. **MCS 模式未开启**：DummyMCS 中的 MCS 状态仍停留在 `Manual` 模式，未切入 `Auto`。
       
    2. **VC 服务未激活**：MCP 控制器的 VC (Vehicle Controller) 状态默认为 `STOP` 挂起状态，导致 MCP 即使收到小车信息也不会下发运动指令包。
       

## 3. 解决方案 (How)

### 操作步骤 (Permanent Fix)

- **Step 1：切换上层 MCS 模式** 进入 **DummyMCS** 软件界面，将 MCS 的 Status 从 `Manual` 更改为 **`Auto`**。
  
- **Step 2：在 MCP HMI 中启动 VC 状态** 在 MCP HMI 的顶部菜单栏按以下路径操作：
  
    > **`Tool`** ➔ **`System`** ➔ **`MCP VHL Control`** ➔ 点击 **`Change VC Status`**
    
    将 VC 状态从 `STOP` 切换为 **`START`**。
    

## 4. 经验与预防 (Action)

- **核心业务逻辑总结 (通用规律)**：
  - **状态联动机制**：VHL 能够自动运行的前提是 **“上层 MCS (Auto) + 调度系统 TSC (Auto) + 车辆控制器 VC (Start) + 天车自身 (Auto/Idle)”** 链路全线通畅，任意节点处于 Manual 或 STOP 都会拦截控制指令。
    
    - **软件功能记忆**：针对 HMI 操作不熟练的问题，需建立核心功能菜单映射表（如 `Tool -> System -> MCP VHL Control` 是管理控制系统底层状态的关键入口）。
  
- **避免同类问题 CheckList (开机/测试前必查)**：
  1. 确认 DummyMCS 状态为 `Auto`
     
    2. 确认 CleanWay 模拟器处于 `Play (▶)` 状态
       
    3. 确认 HMI 中 TSC 为 `Auto`
       
    4. **检查并执行：`Tool -> System -> MCP VHL Control` 确保 VC 为 `Start`**