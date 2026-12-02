# Qlik Sense Data Modelling and Visualization: student materials

Workbooks, slides and lab data for two one-day, hands-on Qlik Sense courses run by Abundent Academy on Qlik Cloud.

| Day | Course | What you will be able to do |
|---|---|---|
| 1 | **DMW297 · Beginner Data Modelling with Qlik Sense** | Load files and a database into Qlik, connect tables correctly, write and debug load script, find and fix data-quality problems |
| 2 | **VWQ107 · Beginner Visualization with Qlik Sense** | Build a six-sheet dashboard with master items, targets and conditional colours, then turn what you find into a bookmark, a story and a 60-second pitch |

No experience with Qlik is needed. Day 1 is helpful for Day 2 but not required.

**Qlik Sense or Qlik Cloud Analytics?** The same product. Qlik Sense is the name in the course titles; Qlik Cloud Analytics is the cloud service you sign in to, where Qlik Sense apps run.

## What's in this repository

| Folder | File | Use it for |
|---|---|---|
| `workbooks/` | [DMW297_Data_Modelling_Student_Workbook.pdf](workbooks/DMW297_Data_Modelling_Student_Workbook.pdf) | Day 1: every lab, step by step, with screenshots |
| `workbooks/` | [VWQ107_Visualization_Student_Workbook.pdf](workbooks/VWQ107_Visualization_Student_Workbook.pdf) | Day 2: every lab, step by step, with screenshots |
| `slides/` | [DMW297_Data_Modelling_Slides.pdf](slides/DMW297_Data_Modelling_Slides.pdf) | Day 1 slides |
| `slides/` | [VWQ107_Visualization_Slides.pdf](slides/VWQ107_Visualization_Slides.pdf) | Day 2 slides |
| `data/` | [Spark_Employees.csv](data/Spark_Employees.csv) | Day 1, Modules 5–8. It contains a few deliberate data problems: don't fix them before Module 8 |
| `data/` | [Spark_Regions.xlsx](data/Spark_Regions.xlsx) | Day 1, Module 7 |
| `data/` | [NexaMem_Order_Analytics.xlsx](data/NexaMem_Order_Analytics.xlsx) | Day 2 case study (and a Day 1 stretch exercise) |
| `data/` | [DMW297_Spark_Reference_Script.qvs](data/DMW297_Spark_Reference_Script.qvs) | Day 1 finished script. Open it only if you get stuck |
| `data/copy-paste/` | [9 script files](data/copy-paste/) | Day 1, Modules 6–8: every piece of script the labs ask you to paste, one file per step |
| `data/copy-paste/` | [VWQ107_Master_items_and_variables.txt](data/copy-paste/VWQ107_Master_items_and_variables.txt) | Day 2, Labs 5–8: every variable, master measure and master dimension, grouped by lab. Copy from it instead of typing |
| | [Data_Pack.zip](Data_Pack.zip) | All the data, script and copy-paste files in one download |

The Spark Electronics tables (`Sales.qvd`, `Products.qvd`, `Stores.qvd`) are not in this repository. They come with every Qlik Cloud trial, in the space called **Trial**.

## How to download

- **Everything at once:** click the green **Code** button at the top of this page, then **Download ZIP**.
- **One file:** click the file, then the **Download raw file** icon at the top right of the preview.

## Before the class

1. **Create your free Qlik Cloud account** at least three working days before Day 1. Follow the [step-by-step guide below](#create-your-free-qlik-cloud-account).
2. **Check the sample data** in your new account ([step 5 of the guide](#step-5-check-the-sample-data)).
3. **Download this repository** and unzip it somewhere easy to find, such as your Desktop.
4. **Use Chrome or Edge.**
5. **For the online class:** if you can, use two monitors: the trainer's shared screen on one, your own Qlik on the other. Otherwise, split one screen side by side. Test your camera, microphone and screen sharing: you will share your screen when you get stuck and at checkpoints.

## Create your free Qlik Cloud account

You need your own Qlik Cloud account for the labs. The free trial lasts **30 days**, needs **no credit card**, and takes about 10 minutes to set up. Keep it after the course to practise.

### Step 1: Open the free-trial page

Go to **[qlik.com/us/free-trial](https://www.qlik.com/us/free-trial)**, or open [qlik.com](https://www.qlik.com) and click **Try for Free**. Under **Qlik Cloud Analytics Trial** (1), click **Try for Free** (2).

Choose the **Qlik Cloud Analytics** trial, not the Qlik Talend Cloud trial on the left. That one is a different product.

![The Qlik Free Trials page: (1) the Qlik Cloud Analytics Trial card, (2) its Try for Free button.](images/account/1_free_trials_page.jpg)

### Step 2: Fill in the form

Type your **first name**, **last name** and **business e-mail** (1), then click **Next (1 of 2)** (2). The grey text in the boxes is only an example.

On the second page, enter your **company name**, **phone number**, **job title** and **country**, then submit the form.

Use your work e-mail: the form asks for a business address, and a personal address may not be accepted.

![The trial form: (1) name and business e-mail, (2) Next.](images/account/2_trial_form.jpg)

### Step 3: Activate your account

1. Qlik sends you an e-mail. Open it and click the activation link. If it hasn't arrived after 10 minutes, check your spam or junk folder.
2. Create your password.
3. If you are asked to choose a **region**, choose the one closest to you. In Malaysia, that is **Singapore**.
4. Wait a minute or two while Qlik sets up your own Qlik Cloud site, called a **tenant**.

When it opens, **bookmark the address**. It looks like `https://<your-tenant>.<region>.qlikcloud.com`, and it is the link you sign in to during the class.

### Step 4: Your first look at Qlik Cloud

You land on **Home**. The bar at the top shows how many days are left in your trial (1). In the menu on the left, click **Catalog** (2).

![Qlik Cloud Home: (1) days left in your free trial, (2) Catalog.](images/account/3_qlik_cloud_home.jpg)

### Step 5: Check the sample data

1. In **Catalog**, click the **list view** icon at the top right (1).
2. Every item lives in the **Trial** space (2).
3. Find **Stores.qvd** (3). Scroll down to see **Sales.qvd** and **Products.qvd**. The app **Spark Electronics – Sales Dashboard** is at the top.

![Catalog in list view: (1) list view, (2) the Trial space, (3) one of the three QVD datasets.](images/account/4_catalog_sample_data.jpg)

You are ready. The day before Day 1, sign in once more to check everything still works.

### If something goes wrong

| Problem | What to do |
|---|---|
| No activation e-mail after 10 minutes | Check your spam or junk folder. Then try the form again with the same e-mail. |
| The form doesn't accept your e-mail | Use your work e-mail address, not a personal one. |
| The QVD files or the sample app are missing | Tell your trainer before the class. There is a fallback. |
| Your trial has expired | Start a new trial with a different e-mail address. It takes about 10 minutes. |

## Course database (Day 1, Lab 7C)

In Lab 7C you connect Qlik to a small PostgreSQL database in the cloud. The login is read-only: it can read two demo tables and nothing else. Type these values exactly as shown (workbook, Lab 7C, steps 4–5):

| Box in Qlik | Value |
|---|---|
| Host name | `aws-1-ap-southeast-1.pooler.supabase.com` |
| Port | `5432` |
| Database | `postgres` |
| User name | `qlik_reader.pnplpoazwzfsxuqwcsit` |
| Password | *Your trainer adds the password here before the class.* |
| SSL Mode | `require` |
| Name | `Spark_SQL` |

## How to copy a script file

1. Open the `data/copy-paste/` folder above and click the file the workbook names.
2. Click the **Copy raw file** icon at the top right of the file preview.
3. In Qlik, click inside the script and press **Ctrl + V** (Mac: **Cmd + V**).

**Day 2:** open `VWQ107_Master_items_and_variables.txt` in a second browser tab and keep it open all afternoon. Select one expression at a time, copy it with **Ctrl + C** (Mac: **Cmd + C**) and paste it into the Qlik box.

## Timetable (both days)

| Time | |
|---|---|
| 09:00 | Modules 1 and 2 |
| 10:30 | Break (15 min) |
| 10:45 | Modules 3 and 4 |
| 12:15 | Recap and Q&A |
| 12:30 | Lunch (60 min) |
| 13:30 | Modules 5 and 6 |
| 15:00 | Break (15 min) |
| 15:15 | Modules 7 and 8 |
| 16:45 | Recap, Q&A and close |

## About the data

- **Spark Electronics** is the sample retailer that ships with Qlik Cloud trials.
- **NexaMem Technologies** is a fictional memory and storage manufacturer. All of its data is synthetic, and any resemblance to a real company is coincidental.
- The employee and region files were generated for this course.

## Notes

Screenshots were taken on Qlik Cloud in November and December 2026. Qlik Cloud is updated often, so a menu may have moved slightly by the time you use it. If your screen looks different, ask your trainer.

Qlik and Qlik Sense are trademarks of QlikTech International AB. These course materials are produced by Abundent Academy and are not affiliated with or endorsed by Qlik.
