# glm53-tpu

GLM-5.3-Flash (320B MoE) serving engine for Kaggle TPU v5e-8, packaged for a
2-command notebook run. Engine code: ARahim3/kaggle-tpu-lab (MIT).

## Run on Kaggle

1. New Notebook → Accelerator: **TPU VM v5e-8**, Internet: **ON**
2. Add Input → attach all three datasets:
   - `anveshbonagiri/glm-5-3-flash-iq3xxs-part1`
   - `anveshbonagiri/glm-5-3-flash-iq3xxs-part2`
   - `anveshbonagiri/glm-5-3-flash-serve-runtime`
3. Cell 1: `!git clone --depth 1 https://github.com/Dhiraj0192/glm53-tpu /kaggle/working/serve`
4. Cell 2: `!cd /kaggle/working/serve && python serve_glm53.py`

The last cell is the server (~6-13 min to READY, up to ~40 min if the compile
cache misses). The READY banner prints the public endpoint URL and API key.

Endpoint speaks OpenAI (`/v1/chat/completions`) and Anthropic (`/v1/messages`) APIs.
