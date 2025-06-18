## Project CNC (Coding and Naming Conventions)
Find below a set of *conventions* (inspired by the [BIDS specification](https://bids-specification.readthedocs.io/en/stable/) that we will use in this project. If you are going to contribute, please, adhere to them so that all members of the project can easily read and check your code. Some of the guidelines might be overkilling a bit but, when collaborating, it is always best to overkill than *underkill*. Although not specified here, there is usually a reason behind each recommendation, so if you get particularly ~~annoyed~~ intrigued by one of them just ask around.

As a general rule: code and name *as if someone was going to read your codes and names*.

- Scripts names should **not** contain *white spaces*. Please, use underscores "_" instead. E.g., `my cool script.py` > `my_cool_script.py`.
- Folder names should **not** contain *white spaces*. Please, use underscores "_" instead. E.g., `my junk folder.py` > `my_junk_folder.py`.
- Avoid using *uppercase* letters whenever possible. Please, use lowercase for **scripts**, **folder** and **variable names** as much as possible. E.g., `Av_Accuracy` > `av_accuracy`.
- Save **all** your outputs of your scripts in the `outputs` folder. Avoid creating intermediate or final outputs in the `data` or in the `analysis_scripts` folders.
- Comment extensively your scripts.
- Organise your analysis files **hierarchically** and keep it **consistent** across folders (i.e., from analysis to outputs) as much as possible. Create a new folder for each independent analysis that you develop. Note that one single analysis can involve multiple scripts and that the term "independent" is deliberately ambiguous to allow for researcher decisions based on the specifics of the project. E.g., is the difference in RT between congruent and incongruent trials an independent analysis from the difference in accuracy between congruent and incongruent trials? The answer to this question might vary depending on characteristics of the project. The point is to try to compartmentalize analysis as much as possible which will reduce the number of errors that slip under our radars. If you feel usure about a particular structure, you can ask around and even if there would be no perfect solution, any *shared* idea would be already good.  See an example here:
```
. ~/mega_cool_project
├── analysis_scripts
│   ├── _functions
│   ├── filtering_outliers
│   ├── data_curation
│   ├── plots
│   ├── encoding_task
│   ├── retrieval_task
│   │   ├── recall
│   │   └── recognition
├── figures
│   ├── children
│   │   ├── encoding_task
│   │   └── retrieval_task
│   │   │   ├── recall
│   │   │   └── recognition
│   ├── young_adults
│   │   ├── encoding_task
│   │   └── retrieval_task
│   │   │   ├── recall
│   │   │   └── recognition
│   ├── whole_sample
│   │   ├── encoding_age_comparison
│   │   └── retrieval_age_comparison
├── outputs
│   ├── children
│   │   ├── encoding_task
│   │   └── retrieval_task
│   │   │   ├── recall
│   │   │   └── recognition
│   ├── young_adults
│   │   ├── encoding_task
│   │   └── retrieval_task
│   │   │   ├── recall
│   │   │   └── recognition
│   ├── whole_sample
│   │   └── age_comparison
│...
```
- Use **meaningful** variable names. Avoid using names such as `variable1` or `p2` as this minimizes readability of the script. **Acronyms** and **abbreviations** are accepted *provided that they are meaningful or documented in their first use*. For instance, `av_acc` would be adequate for `average_accuracy` but `a_accur` would not.
- **Avoid hardcoding values** as much as possible. Whenever needed, please **add a comment** explaining where that value comes from. See an example below:
```
# Number of participants
n_subs = 20 # <----- This is ok hardcoding

# Read-in raw data
task_data <- read_files(1:n_subs)

# Perform analysis
n_subs = 20 # <----- This is unnecesarily hardcoded again and it is error-prone.
av_acc <- mean(task_data$accuracy[1:n_subs])
```
---

### ✅ **NEW: Trace Outputs by Script of Origin**

To ensure full **data provenance** and make debugging or auditing easier:

> **All outputs should be saved under a folder named after the script that generated them.**

Specifically:

* Store outputs in the `derivatives/` folder.
* Create a subfolder named exactly after the script (without `.py`).
* Save all intermediate or final outputs of that script there.

#### 🔧 Example

For a script named:

```
analysis_scripts/01_preprocessing.py
```

Outputs should go in:

```
derivatives/01_preprocessing/cleaned_data.csv
derivatives/01_preprocessing/log_preprocessing.txt
```

#### 💡 Benefits

* Easy to trace outputs to their origin
* Reduces accidental overwriting
* Supports reproducibility and reviews
* Keeps the `outputs/` folder clean for final results or publication figures (optional)

#### 🚦 Tips

* Use the same naming convention (lowercase, no spaces, underscores if needed)
* If a script creates multiple outputs, still keep them in the same subfolder
* If a second script uses those files, make a note in comments or filenames (e.g., `from 01_preprocessing`)

---




- Comment extensively your scripts. This was said before, but it is really important.
- Try to **keep your scripts short**; below 100 lines ideally. In this [paper](https://doi.org/10.1371/journal.pcbi.1007358) you can find very useful recommendations.
- A single script should either process or aggregate, never both. If you are running, computing, or analysing something at the participant level, create a separate script for aggregating the results of that computation. This will ease debugging. 




