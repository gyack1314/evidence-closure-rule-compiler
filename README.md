# 多来源证明规则的递归、否定与撤回

模拟目录范围用试验池名表示。fact 记录来源修订及稳定记录号；revise_scope 可撤回已有完整范围声明。标签及机构全为合成。

## 资料入口

`inputs` 保存独立的合成源文件与场景。文本使用 UTF-8，清单与文件内容绑定。JSON 文件给出本地目标能力、模拟事件、配置或请求。带标识的多条场景可分别读取。

本地使用 Python 3.11 与标准库。下面的命令清点资料完整性，并检查命令行入口及变更检测。

```sh
python3 inventory.py inputs
python3 -m unittest discover -s tests -v
```
