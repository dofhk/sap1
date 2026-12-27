[All modules](../../README.md)  /  [M4](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M4 T1 · Create a customer segmentation table function

**Curriculum 3** · Data Mining

Turn sales rows into a table of customer groups. This example is for practice.

> **Practice example.** The college lists this task under M4. The assigned forecasting material does not specify a segmentation rule or a function signature. The worked example below counts distinct orders. Replace it with the rule and fields in your question. It has not been tested on the lab server.

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create a table function that assigns customers to segments.
- Return one row per customer per year using the segmentation rule supplied.

## Understand the example

A customer with order A on three rows placed one order. A customer with orders A and B placed two. Count **distinct order numbers** within each year and customer. The example labels one order Single and two or more Repeat. It excludes customers with no sales.

## Create and test

1. Open **Curriculum 1 → Catalog → SQL Console**. The curriculum number for the topic is 3. SQL Console is the tool used for this practice version.
2. Run 01. Confirm your assigned schema. Replace XXX everywhere and check the exact sales table in **Catalog → your schema → Tables**. Use a populated physical table from M1 T4.
3. Run 02 to see which years exist. Choose one with data. If your account has a differently named table, update the quoted source in both 02 and 03.
4. Inspect **Functions** in your schema for TF_SEG_PRACTICE_XXX. If absent, paste the complete file 03 and execute from CREATE through the final END; as a single block. For an existing function, inspect it or use a new practice name in every reference.
5. Refresh Functions. Run 04 separately. Change 2011 to the chosen year. You should see SALES_YEAR, CUSTOMER_NUMBER, ORDERS and SEGMENT.
6. Compare one customer with their source orders. Count unique order numbers in that year. Check the segment, then use the function in M4 T2.

## Adapting to a different question

If the examiner supplies thresholds, use the specified comparison, including equality at each boundary. For revenue bands, aggregate the required revenue measure in comparable currency first. Do not reuse an order-count rule for a revenue question. If given a repository template, keep its declared inputs and return types.

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-check-schema.txt](code/01-check-schema.txt) | SQL Console |
| [02-available-years.txt](code/02-available-years.txt) | SQL Console |
| [03-example-create-function.txt](code/03-example-create-function.txt) | SQL Console |
| [04-example-test-year.txt](code/04-example-test-year.txt) | SQL Console |

## Check your result

**Show the examiner**

A query against the function and one customer whose segment you can verify by hand.

**If it goes wrong**

Table functions need parentheses in SELECT. Check quoted names and declared result types. If CREATE is restricted, use the instructor’s designated template or request the missing grant.

**How to explain it**

A table function returns rows that another query or a graphical view can use.

**Related walkthroughs**

- [M1 T4 · Create and populate customer, product and sales tables](../../M1/T4-create-and-load/)

## Follow the source pages

- [College task list · 1](../../References/College/MODULE%20CURRICULUM%20MAPPING.pdf) — Module 4 Task 1 lists the objective only.
- [Segmentation practice · 1](../../References/College/SAP_M4_Segmentation_Practice.pdf) — Practice function and worked example. This is a supplementary guide.

The course mapping lists Curriculum 3, 06_Data_Mining_Chapter_01_Forecasting_Case_Study_en.pdf. Its pages could not be verified. The included three-page forecasting PDF is a rendering of 25NHOP715-SAP-forecasting.docx. The two-page segmentation PDF is a practice example, with no official thresholds supplied.

---

Next in syllabus order → [M4 T2 · Display customer segments for a chosen year](../../M4/T2-year-view/)
