---
type: source
kind: code
origin: "Hugging Face, TRL"
published: unknown
captured: 2026-12-27
location: "https://github.com/huggingface/trl/blob/v1.13.0/trl/generation/vllm_generation.py"
version: "tag v1.13.0"
read: partial (the transfer of weights to vLLM)
route: file
---
# TRL v1.13.0: how the trained LoRA reaches the sampler

## Notes
**What it is and what it can establish:** That this version merges the adapter into the base weights, in their own data type, and loads the merged weights into vLLM before sampling.

**Where it got its information:** first-hand: the library's code, from the tag.

**Limits:** Read, not run. It shows the mechanism, not its effect.

**Left out:** The rest of the file.

## Text
$ git show v1.13.0:trl/generation/vllm_generation.py

        if is_peft_model(model):
            # With PEFT and FSDP/DeepSpeed ZeRO Stage 3, we must gather the full model at once before merging, as
            # merging adapters in a sharded manner is not supported.
            # TODO: does this work with FSDP?
            with self._dist.gather_params(list(model.parameters())):
                model.merge_adapter()

                # Read the vLLM weights while parameters are gathered
                if self._dist.is_fsdp:  # note if using FSDP, gather_params is a no-op
                    # For PEFT with FSDP we need to use the memory efficient post-order traversal
                    yield from self._iter_fsdp_params(model)
                else:
                    # DeepSpeed ZeRO-3 with PEFT
                    for name, param in model.named_parameters():
                        # When using PEFT, we need to recover the original parameter name
                        name = name.removeprefix("base_model.model.").replace(".base_layer", "")
                        # Skip PEFT layers: they don't exist in vLLM, and they are merged already.
                        if model.prefix in name:
                            continue
                        # When module to save, remove its prefix and discard the original module
                        if "original_module" in name:
                            continue
                        name = self._fix_param_name_to_vllm(name, extra_prefixes=["modules_to_save.default."])

                        yield name, param.data
                # Unmerge adapters while parameters are still gathered
                model.unmerge_adapter()
                # Parameters will automatically be repartitioned when exiting the context

[...]

        elif self.mode == "colocate":
            for name, param in self._iter_named_params():
                self.llm.llm_engine.model_executor.driver_worker.model_runner.model.load_weights([(name, param)])
