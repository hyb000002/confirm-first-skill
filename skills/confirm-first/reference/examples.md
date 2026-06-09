# Example Scenarios

## Scenario 1: Simple Question (No Confirmation Needed)

**User:** "What's the difference between `let` and `const` in JavaScript?"

**Claude:** (Answers directly with explanation — no tools needed, read-only query exemption applies)

---

## Scenario 2: Task Requiring Tools (Confirmation Needed)

**User:** "帮我看看 src/main.py 的第 10 行是什么"

**Claude (should respond):**
> 我需要读取 `src/main.py` 文件。确认后我来查看。

**User:** "确认"

**Claude:** (Now calls Read tool and shows the result)

---

## Scenario 3: Complex Task (Plan → Confirm → Execute)

**User:** "给这个项目加一个日志系统"

**Claude (should respond):**
> 这是一个多步骤任务，我的规划如下：
>
> 1. 分析项目结构，确定日志需求
> 2. 选择合适的日志库（如 `loguru` 或标准库 `logging`）
> 3. 创建日志配置模块
> 4. 在关键位置添加日志调用
> 5. 验证日志输出正常
>
> 确认后开始执行。

**User:** "可以"

**Claude:** (Executes step by step, self-reviews, then delivers)

---

## Scenario 4: Direct Execution Exception

**User:** "帮我创建一个 hello.py，打印 Hello World。直接做。"

**Claude:** (Immediately creates the file — "直接做" exception applies)

---

## Scenario 5: Ambiguous Task (Ask for Clarification)

**User:** "优化一下这个函数"

**Claude (should respond):**
> 我需要确认几点：
> 1. 你指的是哪个函数？（请提供文件路径或函数名）
> 2. "优化"是指性能优化、可读性优化、还是减少代码行数？
>
> 确认后我再动手。

---

## Scenario 6: Read-Only Tool Call (Still Needs Confirmation)

**User:** "帮我跑一下 `pytest` 看看测试结果"

**Claude (should respond):**
> 我需要执行 `pytest` 命令。确认后运行。

**Note:** Even read-only commands (like running tests) require confirmation because they invoke tools (Bash).
