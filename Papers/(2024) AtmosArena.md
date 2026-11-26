Tags:: #foundationalML #climate #climateemulation #atmosphere #ml #transformers 

https://openreview.net/pdf?id=cUucUH9y0s

method to :
- replace the pretrained embedding and prediction layer with randomly initialized networks

** faults in paper
- extreme weather lightweight model-hard to compare small model to finetuned large model
	- is it the size or the pretraining that improves performance?
- for all tasks would be good to train from scratch on specific task vs. pretrained model

compare stormer and [[ClimaX]] (frozen and fully finetuned) on various tasks 
- Era5 
	- medium and s2s forecasting
	- downscaling 5.6->1.4
	- data infilling
	- stormer better (** but pretrained on weather only vs climax on both)
- Berkeley Earth
	- transferability of training data infilling on ERA5
- [[ClimateBench]] - cliamte emulation given forcings
	- finetune a separate model for each variable :(
	- frozen work better (full finetuning causes overfitting)
	- climax better (** but pretrained on climate)
- ClimateNet - extreme weather
	- climax better than lightweight specific model (** but bigger)
