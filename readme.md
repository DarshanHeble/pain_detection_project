# Pain Detection Demo

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install torch torchvision numpy opencv-python scikit-image scipy tqdm
```

## Run

```bash
python test.py
```

### Options

```bash
python test.py -unbc_only       # Use UNBC-only checkpoint
python test.py -test_framerate  # Run frame rate benchmark
```
