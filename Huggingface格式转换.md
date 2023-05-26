## Huggingface 转 TencentPretrain

[转换脚本](https://github.com/Tencent/TencentPretrain/blob/main/scripts/convert_llama_from_huggingface_to_tencentpretrain.py)


## TencentPretrain 转 Huggingface
```
python3 scripts/convert_llama_tencentpretrain_to_hf.py \
    --tp_model_dir /path/to/downloaded_tencentpretrain_model \
    --input_dir /path/to/downloaded/llama/weights \
    --model_size 7B \
    --model_name chatflow_7b.bin \
    --output_dir /output/path
```

--tp_model_dir 存放模型的目录  
--model_name 模型文件名  
--input_dir 存放llama原始模型的配置文件和tokenizer，[配置文件格式](https://github.com/CVI-SZU/Linly/wiki/int4%E6%8E%A8%E7%90%86#%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%E6%A0%BC%E5%BC%8F)  
例如：
```
.
├── 13B
│   └── params.json
├── 30B
│   └── params.json
├── 7B
│   └── params.json
└── tokenizer.model
```