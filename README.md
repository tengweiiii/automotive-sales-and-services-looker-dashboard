# automotive-sales-and-services-looker-dashboard
As a regional manager for a chain of car dealerships you need to build out a dashboard to allow you to understand your sales and service departments.

## Accessing the Dataset for the Google Looker Lab
You need to download this dataset (all files) and import them into your Google Drive.

- Upload all these files in your drive. Use the Google Sheets connector in Looker Studio to connect with these Excel worksheets to add data into your report

- In case it doesn't show the files while adding, then, open a blank Google Sheet in your drive.

- Click on Import from the File menu, and then select the relevant file from your drive.

- Then you can use the Google Sheets connector in Looker Studio to connect with these Excel worksheets to add data into your report. Select the data sheets one by one and add them to your report or create a data source.

Create report with two pages as follows:

- One page with 5 different visuals to develop a Sales Dashboard. Rename page one as **Sales**. You may display the charts on this page as below:

  ![Sales Dashboard Layout](/images/sales-dashboard-layout.png)

- One page with 4 different charts to represent a Service dashboard- rename this page to **Service**. You may display the charts on this page as below:
  
  ![Services Dashboard Layout](/images/services-dashboard-layout.png)

Capture the following KPI metrics as visualizations:

### TASK 1

On the **Sales dashboard**, capture the following KPI metrics:

- In the first small rectangle (Panel 1), capture **Profit** (formatted to 1 decimal place in millions of US dollars)

- In the second small rectangle (Panel 2), capture **Quantity sold**

- In the third small rectangle (Panel 3), capture **Quantity sold by model** (as a bar chart)

- In the fourth small rectangle (Panel 4), capture **Average quantity sold**

### TASK 2

On the **Sales dashboard** in the large rectangle (Panel 5), display **Profit by Dealer ID** as a column chart, sorted in ascending order.

### TASK 3

On the **Service dashboard**, capture the following KPI metrics as visualizations:

- In the top left area (Panel 1), capture the **number of recalls per model of car** (as a column chart).

- In the top right area (Panel 2), capture the **customer sentiment** by comparing positive, neutral, and negative reviews (as a treemap).

- In the bottom left area (Panel 3), capture the **quantity of cars sold per month compared to the profit** (as a combo chart from line section).

- In the bottom right area (Panel 4), capture the **number of recalls by model and affected system** (as a pivot table with a heatmap). This will help us understand if there are any outliers for a given model or a specific system.

**NOTE**: Include suitable chart titles and labels for x and y axis.

![Sales Dashboard](/images/sales-dashboard.png)

![Services Dashboard](/images/services-dashboard.png)

Access to my dashboard: https://datastudio.google.com/reporting/e31199a1-aee5-4081-983d-4f9c8021685d
