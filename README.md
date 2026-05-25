# WinRAR_compress_by_depth_XX_layer<br>
WinRAR指定参数压缩Python脚本【手动指定层数版】<br>
<br>
python环境安装<br>
www.python.org/downloads/windows/<br>
<br><br>
功能：按指定深度查找子文件夹并批量压缩，支持分卷、加密、删除源文件等功能<br>
适用场景：需要精准压缩指定层级的子文件夹内容<br>
注意：需提前安装WinRAR，且脚本仅支持Windows系统<br>

<br>
<br>
当前版本（v20260502）的参数如下：<br>
目标压缩层级：查找并压缩第N层子文件夹（根目录为第1层）<br>
TARGET_DEPTH = 3（当前版本默认为3层）<br>
是否递归压缩子目录内容（True=递归，False=仅当前目录）<br>
RECURSIVE_COMPRESS = True<br>
分页显示文件夹列表时的单页数量<br>
PAGE_SIZE = 100<br>

    "add": "a",                  # 核心指令<br>
    "recursive": "-r",           # 递归处理子目录，None=不递归（注意：外部有RECURSIVE_COMPRESS开关，此处应保持一致）<br>
    "delete_source": "-df",      # 压缩完成后删除源文件，None=不删除<br>
    "recovery_record": "-rr10",  # 添加10%恢复记录，None=不添加<br>
    "compress_level": "-m3",     # 压缩级别，None=默认<br>
    "dict_size": "-md32m",       # 字典大小，None=不指定<br>
    "encrypt_filename": "-hp",   # 加密压缩包内文件名，None=不加密文件名<br>
    "exclude_base_path": "-ep1", # 排除压缩包内的基本路径，None=保留完整路径<br>
    "progress_percent": "-idp",   # 显示压缩进度百分比，None=不显示<br>
    "progress_detail": "-idv",    # 显示详细的压缩进度信息，None=不显示<br>
<br>
<br>

# 延迟重试配置（文件系统刷新延迟）<br>
RETRY_MAX = 0       # 最大重试次数（0=不重试）<br>
RETRY_DELAY = 1.0   # 重试间隔时间（秒）<br>
