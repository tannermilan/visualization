# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
      Your answer...

Link to "good" visualization: https://www.census.gov/library/visualizations/interactive/age-sex-pyramid-for-the-united-states.html

Why I classify it as good:

The chart type (population pyramid) is appropriate for showing age/sex distribution of a population. It aligns the data (age groups, male/female) in a way that supports comparison across sexes and cohorts.

It uses a clear visual structure: left side male, right side female, age groups stacked vertically. The viewer can quickly read where the bulges/deficits are.

There is context: age groups are labelled, axes have meaningful scales, and the narration explains “baby boom”, “echo boom”, older female population etc. 
Census.gov

Simplicity and readability: it doesn’t overload with extraneous 3D effects, flashy colours, or multiple chart types in one visual. The design respects perceptual clarity.

It tells a story (for example: aging population, shifts in demographic structure) rather than just presenting raw numbers.

It has an interactive drill-down so that users can hover or click on an age group to see numeric counts

Link to "bad" visualization: https://www.vislies.org/2023/gallery

Why I classify it as bad:

The axis inversion directly contradicts the intuitive visual convention that “upwards = more / worse”. By flipping the axis, the graphic communicates the opposite of what the underlying data show. The positioning/encoding of the chart should align with the meaning of the data – thus, the visualization is misleading 

Because of its unconventional axis and poor labeling, the viewer must work harder to interpret it, increasing cognitive load and reducing accuracy (i.e., interpretive difficulty).

It also likely lacks clear explanation or legend to alert the viewer to the reversed axis which would be needed to interpret it correctly.

The chart also fails by omitting crucial context. For example, it's hard to tell what’s “normal” (e.g., are 800 deaths a lot or a little?). There is no national comparison, no baseline, and no per-capita adjustment.

The chart used unnecessary gradients and shading, which can draw ones eye toward visual design rather than data.

      ```
    - How could this data visualization have been improved?  
      ```
      Your answer...

How it could be improved - "Good" Visualization:

The interactive drill-down could be imporoved or more informative by having or providing additional information such as % of population, historic changes, etc.

It could be imporved by having it highlight key age cohorts with annotation or colour emphasis (e.g., the baby-boom bulge) to guide the viewer’s eye to the main insight.

To ensure accessibility the colours of the chart could be changed so that they are colour-blind friendly and ensure text contrast is sufficient. This could also help improve readability.

The chart could include an explicit “so what?” message —i.e., what are the implications of the age structure (for healthcare, pensions, labour market) to make it more actionable.
      
How it could be improved - "Bad" Visualization:

Flip the Y-Axis to the standard orientation to align with viewer intuition (“up = more”). - e.g., place zero at the bottom and increasing values upwards.

Provide clear annotation/footnotes explaining the axis scale and the legislative event context (so the viewer is not misled by presentation).

Add a descriptive title such as “Gun Deaths Rose After Stand Your Ground Law (2005)” could help tells the story explicitly. Adding units to the axis labels would also help improve interpretability (e.g., “Number of Gun Homicides”). Alternatively, you could add clear footnotes explaining the axis scale and the legislative event context, as well as short annotations near key points which would elph tell the why behind the trend, not just the what.

Could also add contectual references by include a baseline or national comparison line to show relative change. Could also use vertical lines or subtle shading to mark policy changes in conjunction with a legend that explains them them clearly.

If the intent was to compare pre- and post-policy periods, a grouped bar chart or line chart with clear event marker may have been a better way to convey this.
      
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 10/26/2025`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
