# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
What software did you use to create your data visualization?
 
>python and excel.

Who is your intended audience?
 
>the analysis can provide insights that is useful for transportation planners, policy makers and members of the community interested in improving road safety.

What information or message are you trying to convey with your visualization?

>Using Python, I want to investigate the relationship between environmental conditions and collision outcomes. The key question to address here is does darkness increase injury severity?

>Using excel, i aim to invesetigate the human impact of motor vehicle collision by asking the question: Among people with a given injury severity level, which road-user groups make up the largest share?

    
What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 

>Three aspects of design were considered when creating the visualizations: aesthetic, substantive, and perceptual design.

>Aesthetic design focuses on the visual appearance of the visualization.In the Python visualization, a colorblind friendly palette was selected.In the Excel visualization, distinct colors were used to differentiate road-user groups.

>Substantive design focuses on communicatinng meaningful information to the audiences. The Python visualization used percentages rather than raw counts so that injury severity distributions could be fairly compared across lighting conditions with different sample sizes. Further, the total sample sizes were shown above each bar to provide context. In the excel visualization, injury severity was compared across different groups of road users and identify which groups experience the most severe outcomes. 

>Perceptual design focuses on how viewers interpret visual information. I choose simple bar graphs to reduce cognitive load and improve comprehension. For example, the stacked bar chart allowed viewers to compare proportions across lighting conditions. The grouped bar chart allowed direct comparision of injury counts across groups of road user. The layout, color and labels were used to make the important patterns easy to identify to the readers.

How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

>The data cleaning, transfomration and plotting were documented in code. Thus, any one with access to the dataset and pyhton can reproduce the same results. The excel is less reproducible because the chart creation was performed manually. The manual adjustment may introduce inconsistencies if the process is repeated by another person. To help improve reproducibility, one could provide the processed data table and document the steps used to make the chart.
    
How did you ensure that your data visualization is accessible?  

>I used clear titles, axis labels and legends. Furthermore, I chose a color blind firnedly pallete to improve readability for viewers with color vision deficiencies. The sample size was included to reduce reliance on making judegments based on the color alone. Lastly, the bar graph is a straightforward chart type that can be easily interpreted by a broad group of audience.

Who are the individuals and communities who might be impacted by your visualization?  

>The findings are relevant to transportation planners, policymakers, community members interested in improving traffic saety. Pedestrians, cyclists, drivers, and passengers can be impacted by the results because the visualizations highlight groups that experience more severe injury outcomes. Thus, the findings could help support decisions regarding road infrastructure and safety education initiatives.

How did you choose which features of your chosen dataset to include or exclude from your visualization? 

>Features were chosen based on the research question. To investigate the relationship between lighting condition and injury severity, I chose to analyze the variable light and injury. To examine how injury severity differs across road user groups, i chose to eamin the variables road user and user in the csv file. Other variables were exclused to reduce complexity.  



What ‘underwater labour’ contributed to your final data visualization product?

>The underwater labour include exploring the dataset, understand the meaning of variables, handling missing values, cleaning the data. 
>I also spent time experimenting with different chart types, color schemes to improve the readiliblity of the graphs. Those tasks were important for producing accurate and meaningful representation of the data.

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-16`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * Two distinct data visualizations (for example, PNGs, PDFs, or screenshots)
        * Two Markdown files answering all questions for each visualization (including a link to your dataset in both files)
        * One Python file contains the complete code and visualization, and another file (with or without code) contains the visualization.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ Y] Create a branch called `assignment-3`.
- [ Y] Ensure that the repository is public.
- [ Y] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ Y] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
