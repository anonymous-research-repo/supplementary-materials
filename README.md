# Supplementary Materials for TRACE: A Long-Term Conversational Recommendation Dataset with Evolving User Personas

Set the repository root before running commands:

```bash
cd /path/to/supplementary-materials
export SUPPLEMENTARY_ROOT=$(pwd)
```

## Included Code Workflow

1. TRACE dataset construction:

   ```bash
   cd ${SUPPLEMENTARY_ROOT}
   python codes/trace/gpt-4o-generation/preprocess/split_init_and_update.py
   python codes/trace/gpt-4o-generation/preprocess/split_sessions.py
   python codes/trace/gpt-4o-generation/preprocess/behavioral_persona_init.py
   python codes/trace/gpt-4o-generation/preprocess/dialogue_persona_init.py
   python codes/trace/gpt-4o-generation/preprocess/event_generation.py
   bash codes/trace/gpt-4o-generation/run_behavioral_persona_update.sh
   bash codes/trace/gpt-4o-generation/run_dialogue_generation.sh
   ```

2. Build EvoCRS training and ranking data:

   ```bash
   bash codes/evocrs/preprocess/training/build.sh \
     behavioral_persona_extract \
     dialogue_persona_extract \
     persona_update \
     listwise_ranking_v13
   ```

   Supporting builders are also included under `codes/evocrs/preprocess/intermediate_builders` and evaluation builders under `codes/evocrs/preprocess/evaluation`.

3. Train the candidate curator:

   ```bash
   bash codes/candidate_curation/train/train_candidate_curator.sh
   ```

4. Train persona processor and response generator models:

   ```bash
   bash codes/evocrs/train/sft/train_bp_extractor.sh
   bash codes/evocrs/train/sft/train_dp_extractor.sh
   bash codes/evocrs/train/sft/train_p_updater.sh
   bash codes/evocrs/train/sft/train_response_generator_w_p.sh
   bash codes/evocrs/train/sft/train_response_generator_wo_p.sh
   ```

5. Train the public reranker configuration:

   ```bash
   bash codes/evocrs/train/sft_ranker/train_ranker.sh
   ```

6. Run persona processor inference:

   ```bash
   bash codes/evocrs/infer/persona_processor/run_persona_pipeline.sh qwen
   bash codes/evocrs/infer/persona_processor/run_persona_pipeline.sh llama
   ```

   See `codes/evocrs/infer/persona_processor/README.md` for retry/resume options and model-specific environment variables.

7. Run response generation and reranking inference:

   ```bash
   bash codes/evocrs/infer/response_generator/infer_with_persona_llama31.sh
   bash codes/evocrs/infer/response_generator/infer_without_persona_llama31.sh
   bash codes/evocrs/infer/response_generator/infer_with_persona_qwen25.sh
   bash codes/evocrs/infer/response_generator/infer_without_persona_qwen25.sh
   bash codes/evocrs/infer/ranker/ranker_inference.sh
   ```

8. Run included evaluation/analysis scripts:

   ```bash
   python codes/trace/persona_eval/pps/run_pps.py
   python codes/trace/persona_eval/diversity/evaluate_behavior_persona_diversity.py
   ```

