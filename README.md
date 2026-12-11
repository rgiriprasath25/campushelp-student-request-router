# CampusHelp Student Request Router

A prototype LoRA adapter that suggests a category for campus-helpdesk requests: `admissions`, `fees`, `exams`, `it_access`, `hostel_transport`, or `certificates`. Trained with Adaption AutoScientist using `mistralai/Mixtral-8x7B-Instruct-v0.1`.

## Public resources

- **Kaggle model:** https://www.kaggle.com/models/giriprasath77/adaption_camp-26c67044-0464-475f-8390-cb1ebf863e2f
- **Kaggle dataset:** https://www.kaggle.com/datasets/giriprasath77/campushelp-student-request-routing-dataset
- **Hugging Face model:** https://huggingface.co/girigg/adaption_campus_helpdesk_routing
- **Hugging Face dataset:** https://huggingface.co/datasets/girigg/campus_helpdesk_routing

## Data and limitations

The augmented dataset contains 20,200 rows with original and enhanced prompts and completions, plus a `reasoning_trace` field. It also includes broader topics such as academics, finance, and coding; it is not exclusively campus-helpdesk data. The expanded dataset has not been independently audited.

This is an experimental routing aid, not an authority for student, financial, or academic decisions. A staff member should review each prediction. Do not submit personal or sensitive student information.

## License

Apache License 2.0.
