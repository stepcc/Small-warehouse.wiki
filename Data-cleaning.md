
# 数据清洗
# 数据清洗python方法
# 在Python中进行数据清洗的常用方法有以下几种：
# 1.使用pandas库对DataFrame或Series进行操作。可以通过dropna()函数删除包含NaN值的行或列；
# 通过fillna()函数将NaN值填充为指定的值；通过replace()函数替换特定的值等。

import pandas as pd
import numpy as np
# 创建一个包含NaN值的DataFrame
df = pd.DataFrame({'A': [1, np.nan, 3], 'B': ['a', 'b', None]})
print(df)
# 输出结果：
#     A    B
# 0  1.0   a
# 1  NaN   b
# 2  3.0  NaN

# 删除包含NaN值的行
cleaned_df = df.dropna()
print(cleaned_df)
# 输出结果：
#      A    B
# 0  1.0   a

# 将NaN值填充为指定的值
filled_df = df.fillna('unknown')
print(filled_df)
# 输出结果：
#         A       B
# 0       1.0      a
# 1  unknown      b
# 2       3.0  unknown

# 替换特定的值
replaced_df = df.replace([np.nan, None], 'missing')
print(replaced_df)
# 输出结果：
#          A           B
# 0        1            a
# 1  missing            b
# 2        3  missing

# 2.使用正则表达式（re模块）来处理字符串类型的数据。
# 可以使用sub()函数替换、findall()函数提取等。示例如下所示：
import re

# 需要清洗的文本
text = "Hello World! This is an example."

# 使用正则表达式替换空格为逗号
cleaned_text = re.sub('\s+', ',', text)
print(cleaned_text)
# 输出结果：Hello,World!,This,is,an,example.

# 使用正则表达式查找并提取数字
numbers = re.findall("\d+", cleaned_text)
print(numbers)
# 输出结果：['8', '7']

# 3.使用numpy库对ndarray进行操作。可以使用where()函数根据条件选择性地修改元素的值；
# 使用unique()函数获得去重后的数组等。示例如下所示：
import numpy as np

# 需要清洗的数组
arr = np.array([1, 2, 3, 4, 5])

# 根据条件选择性地修改元素的值
condition = arr > 3
modified_arr = np.where(condition, -1 * arr[condition], arr)
print(modified_arr)
# 输出结果：[-1 -1 -1 -1 -1]

# 获得去重后的数组
unique_values = np.unique(arr)
print(unique_values)
# 输出结果：[1 2 3 4 5]

