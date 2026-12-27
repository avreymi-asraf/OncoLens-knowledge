---
type: source
kind: code
origin: "Hugging Face, TRL"
published: unknown
captured: 2026-12-27
location: "https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/generation/vllm_generation.py"
version: "commit 651791e, the head of main on 2026-12-27"
read: partial (the transfer of weights to vLLM)
route: file
---
# TRL main, December 2026: how the trained LoRA reaches the sampler

## Notes
**What it is and what it can establish:** That the library still merges the adapter and casts the result to the data type of the base weight when the sampler shares the GPU with the trainer, and can send the adapter alone when the sampler is a separate server started for it.

**Where it got its information:** first-hand: the library's code, from the commit.

**Limits:** Read, not run. Whether the rounding still harms a run in this version was not tested by anyone we found.

**Left out:** The rest of the file.

## Text
$ git show 651791e:trl/generation/vllm_generation.py

@torch.no_grad()
def _merge_lora(module: "LoraLayer", weight: torch.Tensor) -> torch.Tensor:
    """
    Merge the active adapters of a LoRA layer into the weight it adapts, out of place.

    The training model is left untouched: merging into it and unmerging after the sync leaves rounding errors in the
    frozen weight (#7423), and the unmerge can land before vLLM has read the merged weight (#8003).

    Args:
        module ([`~peft.tuners.lora.LoraLayer`]):
            LoRA layer whose active adapters are merged.
        weight (`torch.Tensor`):
            Weight adapted by `module`, dequantized if it is quantized.

    Returns:
        `torch.Tensor`:
            Merged weight, in the dtype of `weight`.
    """
    merged = weight
    for adapter in module.active_adapters:
        if adapter in module.lora_variant:  # e.g., DoRA
            merged = module.lora_variant[adapter].merge_safe(module, adapter, merged)
        elif adapter in module.lora_A or adapter in module.lora_embedding_A:
            merged = merged + module.get_delta_weight(adapter)
    return merged.to(weight.dtype)

[...]

        # Adapter-only vLLM sync is derived from a PEFT model plus a server started with `--enable-lora`, rather
        # than configured. Rank 0 probes and broadcasts the answer in `_init_vllm`.
        self.lora_sync = False

[...]

                        if param in lora_layers:
                            weight = _merge_lora(lora_layers[param], weight)
                        yield name, weight

[...]

        elif self.mode == "colocate":
            # `reload_weights` runs `start_reload` / `finish_reload` around `model.load_weights`, and the finishing hook
            # re-applies the kernel-format conversion that some layers do once at load. Calling `load_weights` directly
            # skips it, which overwrites rearranged expert weights (Blackwell FlashInfer MoE) with their checkpoint
            # layout. See https://github.com/vllm-project/vllm/pull/57011
            model_runner = self.llm.llm_engine.model_executor.driver_worker.model_runner
            model_runner.reload_weights(weights_iterator=self._iter_named_params(), is_checkpoint_format=True)
