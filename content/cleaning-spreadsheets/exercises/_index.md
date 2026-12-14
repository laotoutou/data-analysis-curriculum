+++
title = "Exercises: Cleaning Data"
date = 2021-10-01T09:28:27-05:00
draft = false
weight = 2
+++

## Getting Started

Now that we have covered what cleaning data is and why its important, the different types of data cleaning techniques, and types of dirty data we can put it into practice!

Download the below dataset to your machine and upload it into Excel.

{{% resources style="blue" title="Random Data starter set" /%}}

### Optional import check

1. Download the [three-record identifier CSV](https://spreadsheettoapp.ai/examples/csv-identifier-check.csv). Open it in a text editor and read the three values in the `ExternalID` column.
2. Import the CSV into a separate sheet. Set the `ExternalID` column to Text during import. In Excel, use **Data > From Text/CSV** and [set the column's type in Power Query](https://support.microsoft.com/en-us/excel/keeping-leading-zeros-and-large-numbers). If Excel asks how to handle the inferred type, choose **Replace Current** before loading.
3. Check that the import has three data rows and shows `001`, `1`, and `010` in that order. Compare the first two IDs before deciding whether any records are duplicates.

{{% expand "Check Your Solution" %}}
The raw file has three rows and three different identifiers. If the import converts the first column to numbers, it can still have three rows while showing only two distinct IDs: `1` and `10`. Reimport the original CSV with `ExternalID` set to Text before cleaning duplicates.
{{% /expand %}}

## Code Along

{{% notice blue Note "rocket" %}}
Don't hesitate to reach out to course staff and your fellow students if you want to talk through the data set or a potential spot that needs to be cleaned!
{{% /notice %}}

### Missing Data

Excel has many built-in tools that allow the user to handle missing data. We will explore a few of those options below to help clean a randomly generated dataset that includes the following:
`first_name`, `last_name`, `email`, `employer`, `username`, `password`, `ipv4_address`, `user_agent`, `datetime`, `company`, `city`, `transaction_total`

1. Conditional Formatting: Excel allows you to use conditional formatting to highlight specific cells that meet a certain criteria. Lets start by highlighting cells that do not contain any data.
   - Select columns A - M. Once selected, click `Format` > `Conditional Formatting`. Under the `Format cells if...` section select `Is empty`. All cells missing data should now be highlighted. This provides a visual indicator for you so you can more easily scan through.

{{% notice green Tip "rocket" %}}
Consider color-coding different rules applied through conditional formatting so that you can differentiate what each highlighted cell indicates.
{{% /notice %}}

### Irregular Data

You will notice some possible outliers in the `transaction_total` column. In cell M22 there is a total of $8,442,352.95 for a transaction. Let's check to see if this or any other data within the column is irregular. To do so we need to identify the [interquartile range]({{% relref "../../eda-with-spreadsheets/reading/summary-statistics/_index.md#interquartile-range" %}}).

Select your cells where you want to store your lower, upper, and interquartile ranges and make the necessary calculations using the values within column M.

{{% expand "Check Your Solution" %}}
```console
lower quartile "=QUARTILE(M2:M, 1)"
upper quartile "=QUARTILE(M2:M, 3)"
interquartile "q3-q1"
```
{{% /expand %}}

Now that we have found the interquartile range we can apply some conditional formatting to highlight desired values.

1. Select column M and apply conditonal formatting to highlight any value that is above or greater than the upper quartile.

### Unnecessary Data

1. Further Conditional Formatting:
   - You may have noticed that there are two columns labeled "email". They look similar enough but lets apply conditional formatting so that we know they are identical, meaning duplicated or redundant data.
   - Select column C. Click `Format` > `Conditional Formatting` once more and select `Add another rule`. Since we only want to check the data below our column header change the `Apply to range` section to `C2:C604`.
   - Under `Format rules`, select `Custom formula is`, enter `=C2=G2`, and click Done. The rule highlights cells in column C whose values match column G on the same row. Check that all 603 cells in the range are highlighted before treating the column as redundant.
   - Are there any other columns within the dataset that seem unnecessary or not important to have?

### Inconsistent Data

1. Not only did we have duplicate emails within the dataset but there are also invalid and inconsistent emails. Apply conditional formatting to ensure that all emails contain an `@`.
   - Also check to make sure emails do not start with an `@` sign as that is also invalid.
1. The `transaction_total` column also has some inconsistencies.
   - All columns contain a `$` sign. This might make analysis difficult later on. These should be removed from all cells within the column. You can do so by selecting column M, clicking on `Format` > `Number` > `Number`.

## Submitting Your Work

When finished store a copy of the spreadsheet within your google drive.

Copy the link to your spreadsheet and paste it into the submission box in Canvas for **Exercises: Cleaning Data** and click *Submit*.
