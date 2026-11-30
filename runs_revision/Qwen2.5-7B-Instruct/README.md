# Qwen2.5-7B-Instruct revision results

These tables report the Qwen2.5-7B-Instruct runs for CEmoSteer. The primary evaluation uses layer 13, coefficient 8, and 56 English scenarios. Tables of composition effects cover the 42 ordered pairs of distinct emotions. For each pair, target gain is measured against unsteered replies and the change in the subtracted emotion is measured against target-only steering.

The top-level composition tables use the mapped GoEmotions encoder. The `llama-3.3-70b-instruct` directory gives the independent judge’s pair-level results on its 0–100 rating scale. The calibration comparison distinguishes the 56-scenario evaluation from the 48 scenarios outside the original calibration sample. The original and separate calibration samples selected the same primary setting and share its test outputs.

The P2, P3, P4, P6, and P7 tables report direct negative steering, instruction prompting, five sampled generations per scenario, relative intervention strength, and centered directions, respectively. Additional tables cover extraction separability, operating-point stability, specificity, lexical degeneration, direction geometry, additivity, and matched controls.
