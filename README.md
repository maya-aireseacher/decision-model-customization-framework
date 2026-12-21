# Decision Model Customization Framework

A staged evaluation framework for determining when to customize a decision model with your organization's historical decisions, and how to measure whether that customization actually improved performance.

## What it is

This framework guides you through four stages: baseline measurement, data readiness assessment, customization execution, and production validation. Each stage includes specific criteria and a scoring mechanism to help you decide whether to proceed.

## Who it is for

Developers and teams evaluating whether to fine-tune a decision model (for contracts, content ranking, resource allocation, or similar tasks) or use a general-purpose model as-is. Assumes you have access to historical decisions your organization has already made.

## How to use it

1. Read FRAMEWORK.md for the stage descriptions and decision criteria
2. Use scoring_sheet.csv to record your scores for each criterion
3. At each stage gate, sum your scores and compare against the threshold
4. If you pass all gates and customize the model, return to Stage 4 to validate production performance

The framework assumes you can measure task accuracy with a held-out test set. If you cannot define a quantitative success metric, this framework will not help you.

## Limitations

- Focused on supervised decision tasks where you have labeled examples of past decisions
- Does not cover reinforcement learning, unsupervised methods, or tasks without clear ground truth
- Scoring thresholds are guidelines; your risk tolerance and cost constraints may differ
- Does not prescribe specific fine-tuning hyperparameters or tools
- Assumes you can legally and ethically use your historical decision data for training

## Contributing

This framework is released under the MIT License. If you adapt it for a new decision domain or find a stage that consistently predicts failure, open an issue or pull request with your findings and evidence.

## Further reading

- [Customization Emerges as Key Trend in Decision Model Use](https://www.techaimag.com/ai-news/customization-emerges-as-key-trend-in-decision-model-use)
- [Teaching a small model your job (sqwish.ai)](https://sqwish.ai/blog/what-fine-tuning-bought-us)
- [Client Challenge (nature.com)](https://www.nature.com/articles/s41598-026-62884-7)
- [As decision model use skyrockets, is customization is the next frontier? (winzheng.com)](https://www.winzheng.com/en/article/sqwish-labs-custom-decision-models)
- [2026.findings emnlp.315 (aclanthology.org)](https://aclanthology.org/2026.findings-emnlp.315.pdf)
- [Customization of Decision Models: New Frontiers in AI (elites.zone)](https://elites.zone/en/news/article-1794981742902-0le3b8p5fp4c)
- [Sqwish Labs lets users train decision models with custom data (techloy.com)](https://www.techloy.com/brief/sqwish-labs-lets-users-train-decision-models-with-custom-data-mznr30/)
- [Heisenberg Institute research overview](https://www.heisenberg.institute)
