# ODPT_trial

A beginner trial project that calls Japan's [ODPT](https://developer.odpt.org/) (Open Data of Public Transportation) API to fetch and explore transit open data.

The Python package name in `pyproject.toml` is `odpt-project` (version 0.1.0).

## Status

Early-stage trial. This is not a finished application: there is one Jupyter notebook, no command-line interface, and no license file yet.

## What it does today

`data_display.ipynb` defines a small helper, `get_odpt_data(rdf_type, filters=None)`, that:

- Reads credentials from a `.env` file
- Requests a resource type whose name starts with `odpt:` (for example `odpt:Airport`)
- Optionally adds query filters such as `dc:title`, `odpt:operator`, `odpt:railway`, or `limit`
- Returns the JSON list from the API

A saved run of the notebook called `get_odpt_data('odpt:Airport')` with no filters and printed: **257 records**. The next cell previews the first five (`odpt:Airport` entries such as Addis Ababa, Adelaide, Asahikawa, Auckland, and Amsterdam).

The result is stored in a variable named `all_railways` even though the request is for airports. A commented example shows how you might later request `odpt:Station` with Tokyo Metro filters; that example is not executed in the saved notebook.

`pandas` is listed as a dependency but is not used in the notebook yet.

## Stack and requirements

- Python 3.13 or newer (`.python-version` is `3.13`; the saved notebook ran on Python 3.13.5)
- [uv](https://docs.astral.sh/uv/) for the environment (`uv.lock` is in the repo)
- Declared dependencies: `requests`, `python-dotenv`, `pandas`

Jupyter / `ipykernel` are **not** listed in `pyproject.toml`. You will need a way to open the notebook (VS Code, Cursor, JupyterLab, or a separately installed Jupyter) and should select the `.venv` kernel (that is the kernel name saved in the notebook).

## Setup

1. Install Python 3.13+ and [uv](https://docs.astral.sh/uv/).
2. Clone this repository and install the locked dependencies:

   ```bash
   git clone https://github.com/Kimiaodayo/ODPT_trial.git
   cd ODPT_trial
   uv sync
   ```

   This creates a `.venv` directory from `uv.lock`.

3. Create a `.env` file in the project root (the file is gitignored; this repo has no `.env.example`). At minimum:

   ```env
   ODPT_API_KEY=your_api_key_here
   ```

   You can optionally set `ODPT_API_ENDPOINT`. If it is unset, the notebook defaults to:

   `https://api.odpt.org/api/v4/gtfs/`

   The API key is sent as the query parameter `acl:consumerKey`. This repository does not document how to register for a key. See the official ODPT developer site: [https://developer.odpt.org/](https://developer.odpt.org/).

## Run the notebook

1. Open `data_display.ipynb`.
2. Choose the `.venv` Python interpreter / kernel.
3. Run the cells in order.

The first code cell imports `os`, `json`, `requests`, `urllib.parse`, and `dotenv`. The second cell loads `.env`, checks that `ODPT_API_KEY` is set (raises `ValueError` if it is missing), defines `get_odpt_data`, and fetches `odpt:Airport`. The third cell shows `all_railways[:5]`.

If the default endpoint does not work for the data type you request, set `ODPT_API_ENDPOINT` in `.env` to the base URL that matches the official API docs. The successful 257-record result is from a saved notebook run; the `.env` used for that run is not in the repository.

## Project layout

| Path | Role |
| --- | --- |
| `data_display.ipynb` | The only application code today |
| `pyproject.toml` / `uv.lock` | Project metadata and locked dependencies |
| `.python-version` | `3.13` |
| `.gitignore` | Ignores `.venv`, `.env`, `config.json`, and other local files |

## Next steps

Natural follow-ups already hinted at in the notebook or dependencies:

- Run or adapt the commented `odpt:Station` example (filters such as `odpt:operator` / `dc:title`)
- Try other types mentioned in the helper docstring, such as `odpt:Railway`
- Use `pandas` (already declared) to tabulate or explore the JSON results
- Look at GTFS-related ODPT endpoints if you need schedule feeds (the default endpoint path includes `/gtfs/`)

Grok Build or the Grok API may be used later as a coding assistant to help grow this trial into a clearer data tool. They are **not** integrated in the repository today.

## License

A license has not been added yet.

---

# ODPT_trial（中文）

面向编程初学者的试验项目：调用日本 [ODPT](https://developer.odpt.org/)（公共交通开放数据）API，拉取并查看交通相关开放数据。

`pyproject.toml` 中的包名为 `odpt-project`（版本 0.1.0）。

## 现状

早期试验阶段。还不是完整应用：目前只有一个 Jupyter notebook，没有命令行入口，也尚未添加许可证。

## 目前能做什么

`data_display.ipynb` 里定义了辅助函数 `get_odpt_data(rdf_type, filters=None)`，它会：

- 从 `.env` 读取凭据
- 按以 `odpt:` 开头的资源类型发起请求（例如 `odpt:Airport`）
- 可选地加上筛选参数，如 `dc:title`、`odpt:operator`、`odpt:railway`、`limit`
- 返回 API 给出的 JSON 列表

notebook 中已保存的一次运行调用了 `get_odpt_data('odpt:Airport')`（无筛选），并打印：**共 257 条**。下一格预览了前五条（如亚的斯亚贝巴、阿德莱德、旭川、奥克兰、阿姆斯特丹等 `odpt:Airport` 记录）。

结果存放在变量 `all_railways` 中，尽管实际请求的是机场数据。notebook 里还有一段已注释的示例，演示如何按东京地铁等条件请求 `odpt:Station`；该示例在已保存的运行中并未执行。

`pandas` 已写入依赖，但尚未在 notebook 中使用。

## 技术栈与运行环境

- Python 3.13 或更高（`.python-version` 为 `3.13`；已保存的 notebook 运行于 Python 3.13.5）
- 使用 [uv](https://docs.astral.sh/uv/) 管理环境（仓库内有 `uv.lock`）
- 已声明依赖：`requests`、`python-dotenv`、`pandas`

Jupyter / `ipykernel` **没有**写在 `pyproject.toml` 中。需要自行用 VS Code、Cursor、JupyterLab 或另外安装的 Jupyter 打开 notebook，并选择名为 `.venv` 的内核（这是 notebook 里保存的内核名称）。

## 安装

1. 安装 Python 3.13+ 和 [uv](https://docs.astral.sh/uv/)。
2. 克隆本仓库并安装锁定的依赖：

   ```bash
   git clone https://github.com/Kimiaodayo/ODPT_trial.git
   cd ODPT_trial
   uv sync
   ```

   该命令会根据 `uv.lock` 创建 `.venv`。

3. 在项目根目录创建 `.env`（该文件已被 gitignore；仓库中没有 `.env.example`）。至少需要：

   ```env
   ODPT_API_KEY=your_api_key_here
   ```

   也可以设置 `ODPT_API_ENDPOINT`。若不设置，notebook 默认使用：

   `https://api.odpt.org/api/v4/gtfs/`

   API 密钥会作为查询参数 `acl:consumerKey` 发送。本仓库没有说明如何申请密钥，请参阅 ODPT 官方开发者站点：[https://developer.odpt.org/](https://developer.odpt.org/)。

## 运行 notebook

1. 打开 `data_display.ipynb`。
2. 选择 `.venv` 中的 Python 解释器 / 内核。
3. 按顺序运行各个 cell。

第一个 cell 导入 `os`、`json`、`requests`、`urllib.parse` 和 `dotenv`。第二个 cell 加载 `.env`，检查是否设置了 `ODPT_API_KEY`（未设置会抛出 `ValueError`），定义 `get_odpt_data`，并拉取 `odpt:Airport`。第三个 cell 显示 `all_railways[:5]`。

如果默认端点对你请求的数据类型无效，请在 `.env` 中把 `ODPT_API_ENDPOINT` 改成与官方文档一致的基址。257 条成功结果来自已保存的 notebook 运行记录，当时使用的 `.env` 不在仓库中。

## 目录说明

| 路径 | 作用 |
| --- | --- |
| `data_display.ipynb` | 目前唯一的应用代码 |
| `pyproject.toml` / `uv.lock` | 项目元数据与锁定的依赖 |
| `.python-version` | `3.13` |
| `.gitignore` | 忽略 `.venv`、`.env`、`config.json` 等本地文件 |

## 下一步

与现有代码或依赖直接相关的后续方向：

- 运行或改写已注释的 `odpt:Station` 示例（如 `odpt:operator` / `dc:title` 筛选）
- 尝试 docstring 中提到的其他类型，例如 `odpt:Railway`
- 用已声明的 `pandas` 把 JSON 结果整理成表格并继续探索
- 如需时刻表类数据，可了解 ODPT 的 GTFS 相关接口（默认端点路径中含有 `/gtfs/`）

之后可能会用 Grok Build 或 Grok API 作为编程助手，帮助把这个试验做成更清晰的数据工具。它们**尚未**接入本仓库。

## 许可证

尚未添加许可证。
