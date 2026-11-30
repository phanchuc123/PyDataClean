
# First Clean

## Bước 1: Cài đặt

```bash
pip install pydataclean
```

## Bước 2: Tạo dữ liệu

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30]
})
```

## Bước 3: Làm sạch dữ liệu

```python
from pydataclean import AutoCleaner

clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

## Kết quả

Dữ liệu được xử lý thông qua AutoCleaner.
