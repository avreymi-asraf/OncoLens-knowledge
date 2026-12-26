---
type: source
kind: dataset
origin: "Ji, Weng, Li, Tang, Lou, Zhang (Soochow University, Peking University)"
published: 2026-05-22
captured: 2026-12-25
location: "https://huggingface.co/datasets/iiiiGray/MemReread-Training-Data"
version: "revision 65bf25f"
read: partial (size and schema)
route: file
---
# MemReread: size and fields of the released training data

## Notes
**What it is and what it can establish:** The size and the fields of the training and validation files, as the Hugging Face data server reports them: HotpotQA questions, each with a long context and its accepted answers. The file names are the ones the training script asks for.

**Where it got its information:** first-hand: the authors' upload, measured by the host.

**Limits:** The card is an empty template. The fields `score_boxed_instruct` and `score_contains_pretrain` hold two values for each question (host statistics, not stored), and look like earlier attempts of two models, perhaps used to filter questions; neither the paper nor the card says. The same files were uploaded again in 2026-09 as MemAgent-Qwen3-4B-Training-Data, which suggests the 4B baseline saw the same questions.

**Left out:** the questions themselves.

## Text
$ curl -sL "https://datasets-server.huggingface.co/size?dataset=iiiiGray/MemReread-Training-Data"
{"size":{"dataset":{"dataset":"iiiiGray/MemReread-Training-Data","num_bytes_original_files":552641213,"num_bytes_parquet_files":552641213,"num_bytes_memory":892541448,"num_rows":8320,"estimated_num_rows":null},"configs":[{"dataset":"iiiiGray/MemReread-Training-Data","config":"default","num_bytes_original_files":552641213,"num_bytes_parquet_files":552641213,"num_bytes_memory":892541448,"num_rows":8320,"num_columns":13,"estimated_num_rows":null}],"splits":[{"dataset":"iiiiGray/MemReread-Training-Data","config":"default","split":"train","num_bytes_parquet_files":543417525,"num_bytes_memory":877587304,"num_rows":8192,"num_columns":13,"estimated_num_rows":null},{"dataset":"iiiiGray/MemReread-Training-Data","config":"default","split":"validation","num_bytes_parquet_files":9223688,"num_bytes_memory":14954144,"num_rows":128,"num_columns":13,"estimated_num_rows":null}]},"pending":[],"failed":[],"partial":false}

[...]

$ curl -sL "https://datasets-server.huggingface.co/info?dataset=iiiiGray/MemReread-Training-Data"
{"dataset_info":{"default":{"description":"","citation":"","homepage":"","license":"","features":{"data_source":{"dtype":"string","_type":"Value"},"prompt":[{"content":{"dtype":"string","_type":"Value"},"role":{"dtype":"string","_type":"Value"}}],"context":{"dtype":"string","_type":"Value"},"ability":{"dtype":"string","_type":"Value"},"reward_model":{"ground_truth":[{"dtype":"string","_type":"Value"}],"style":{"dtype":"string","_type":"Value"}},"extra_info":{"index":{"dtype":"int64","_type":"Value"},"num_docs":{"dtype":"int64","_type":"Value"},"question":{"dtype":"string","_type":"Value"}},"responses_pretrain":[{"dtype":"string","_type":"Value"}],"responses_instruct":[{"dtype":"string","_type":"Value"}],"score_boxed_pretrain":[{"dtype":"float64","_type":"Value"}],"score_contains_pretrain":[{"dtype":"bool","_type":"Value"}],"score_boxed_instruct":[{"dtype":"float64","_type":"Value"}],"score_contains_instruct":[{"dtype":"bool","_type":"Value"}],"__index_level_0__":{"dtype":"int64","_type":"Value"}},"builder_name":"parquet","dataset_name":"mem_reread-training-data","config_name":"default","version":{"version_str":"0.0.0","major":0,"minor":0,"patch":0},"splits":{"train":{"name":"train","num_bytes":877587304,"num_examples":8192,"dataset_name":null},"validation":{"name":"validation","num_bytes":14954144,"num_examples":128,"dataset_name":null}},"download_size":552641213,"dataset_size":892541448}},"pending":[],"failed":[],"partial":false}
