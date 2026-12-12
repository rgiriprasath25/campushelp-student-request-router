---
base_model: mistralai/Mixtral-8x7B-Instruct-v0.1
library_name: peft
pipeline_tag: text-generation
tags:
- adaption
- lora
- campus-helpdesk
---

# CampusHelp Student Request Router

CampusHelp is a prototype LoRA adapter for routing short, fictional student helpdesk messages to one of six campus service categories:

- `admissions`
- `fees`
- `exams`
- `it_access`
- `hostel_transport`
- `certificates`

The intended output is one category label. The model is a routing aid, not an authority for student, financial, or academic decisions.

## Model details

- **Base model:** [mistralai/Mixtral-8x7B-Instruct-v0.1](https://huggingface.co/mistralai/Mixtral-8x7B-Instruct-v0.1)
- **Adapter type:** LoRA (PEFT)
- **Training method:** supervised instruction tuning with Adaption AutoScientist
- **Training recipe:** 7 epochs, LoRA rank 64, alpha 128; target modules `q_proj`, `k_proj`, `v_proj`, and `o_proj`
- **Adapter file:** `adapter_model.safetensors`

This repository contains the adapter, not the full base-model weights. Load it together with the base model above using compatible Transformers and PEFT versions. The base model is large and may require substantial GPU memory to run.

## Training data

The initial dataset was generated with Adaption's Invent a Dataset tool and contained 1,000 fictional campus-support examples. Adaption then applied domain and diversity data expansion during the AutoScientist run. The dataset was intended to contain no real student records. The final training data was not independently audited for every label or duplicate.

## Evaluation

Adaption's AutoScientist results page reported a head-to-head win-rate chart of **18 for the base model** and **82 for the adapted model**, with a displayed run gain of **82.1%**. This is the platform's win-rate comparison on its evaluation data; it is **not** a conventional classification accuracy or macro-F1 score. No independent real-world evaluation results are claimed here.

## Intended use and limitations

Use this adapter only as a prototype for routing fictional or appropriately authorized campus-support requests. A staff member should review every prediction before action is taken.

- It only covers the six labels listed above; other requests may be misrouted.
- The training examples were generated synthetically and may not reflect how students at a particular institution write.
- The reported platform win rate does not establish accuracy on real student messages.
- Do not submit personal, confidential, or sensitive student information to this model.
- Test on a separate, reviewed dataset before any practical deployment.

## License and reuse

The upstream base model repository lists Apache-2.0. The license for this adapter and generated training data should be selected only after checking the applicable Adaption terms and any other data terms. See the [base model repository](https://huggingface.co/mistralai/Mixtral-8x7B-Instruct-v0.1) for its license and usage conditions.
