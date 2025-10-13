## Installation
This project is based on Threestudio. Our experiments default to the stable-diffusion-v2-1-base model, and all were conducted on an NVIDIA 3090 GPU. Below is an example of the installation:
```
conda create -n tbsd python=3.9
conda activate tbsd

pip install torch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0

pip install ninja
pip install -r requirements.txt
```
## Running generation
Here are a few examples with different prompts:
```
python launch.py --config configs/tbsd.yaml --train --gpu 0 system.prompt_processor.prompt="An ice cream sundae"

python launch.py --config configs/tbsd.yaml --train --gpu 1 system.prompt_processor.prompt="Bagel filled with cream cheese and lox"

python launch.py --config configs/tbsd.yaml --train --gpu 2 system.prompt_processor.prompt="A 3D model of an adorable cottage with a thatched roof"

```

We will make the complete code available after the paper is accepted.
