
# 🚀 PyDataClean

![License](https://img.shields.io/badge/license-MIT-blue)
![Python](https://img.shields.io/badge/python-3.10+-blue)

PyDataClean là thư viện Python hỗ trợ làm sạch dữ liệu,
xử lý giá trị khuyết thiếu và chuẩn hóa dữ liệu Pandas.

## ⚡ QuickStart

```python
import pandas as pd
from pydataclean import AutoCleaner

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30]
})

clean_df = AutoCleaner().fit_transform(df)

print(clean_df)
```

## 📦 Installation

```bash
pip install pydataclean
```

## 📚 Documentation

Đọc tài liệu tại:
https://my-org.github.io/pydataclean/

## 🤝 Contributing

Đọc CONTRIBUTING.md trước khi gửi Pull Request.

## 📜 License

MIT License.
