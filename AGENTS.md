# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

sd-scripts (kohya-ss) is a Python CLI toolkit for training/fine-tuning Stable Diffusion models (LoRA, DreamBooth, ControlNet, etc.). It is not a web application — there are no servers or services to start. All scripts are invoked via `accelerate launch` or directly with `python`.

### Environment

- **Python venv** is at `/workspace/venv`. Activate with `source /workspace/venv/bin/activate`.
- **PyTorch** is installed CPU-only (no GPU in Cloud VM). This is sufficient for running all tests and verifying script argument parsing/imports.
- **accelerate** is configured at `~/.cache/huggingface/accelerate/default_config.yaml` for CPU-only, no distributed training, fp16 mixed precision.
- The `kernels` package warning (`Failed to load CPU gemm_4bit_forward`) is benign — it does not affect functionality.

### Common commands

- **Run tests:** `source venv/bin/activate && pytest -v` (see `pytest.ini` for config)
- **Verify a training script:** `source venv/bin/activate && python <script>.py --help`
- **Import verification:** `python -c "import library.train_util; import library.config_util"` confirms the editable install is working.

### Notes

- No linter (ruff, flake8, pylint, etc.) is configured in this project. SyntaxWarnings in tests come from existing code (invalid escape sequences in docstrings) and are expected.
- PyTorch is **not** listed in `requirements.txt` and must be installed separately before running `pip install -r requirements.txt`. The update script handles this.
- CI (`.github/workflows/tests.yml`) tests against Python 3.10 with PyTorch 2.4.0 and 2.6.0. The Cloud VM uses Python 3.12.3 which is also supported.
- `dadaptation==3.2` is an additional test dependency required by the optimizer tests (installed in CI but not in `requirements.txt`).
- Training scripts require actual model weights and dataset files to run training. For development, use `--help` flags and `pytest` to validate changes.
