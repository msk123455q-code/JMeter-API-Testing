# Assignment No. 5 – API Testing with JMeter

## Project Overview

This project contains an automated API testing suite built using Apache JMeter. It validates the standard **CRUD (Create, Read, Update, Delete)** development lifecycle loop against a remote sandbox server, utilizing external **CSV Data-Driven Testing** mechanics to iteratively inject parallel user profiles.

---

## Learning Objectives Completed

* **JMeter Test Plan Architecture:** Designed a structural test plan tracking node tree layout featuring Thread Groups, Config Elements, Samplers, and Listeners.
* **CRUD Lifecycle Automation:** Automated an API validation sequence processing dependency actions step-by-step from data generation to removal.
* **Data-Driven Execution Elements:** Implemented dynamic parameter tokens reading from external spreadsheet structures (.csv) to drop static hardcoded variable strings.

---

## Test Plan Structure & Workflow

The JMeter execution path follows a strict hierarchical layout to optimize global configurations and handle authentication seamlessly:

* 📁 **API CRUD Assignment (Root Test Plan)**
* ⚙️ **Thread Group** *(Configured for 3 loops to match dataset rows)*
* 🛠️ **HTTP Request Defaults** *(Manages secure global connection routing to [https://reqres.in](https://reqres.in))*
* 🛠️ **HTTP Header Manager** *(Injects required Content-Type: application/json and security headers)*
* 📄 **CSV Data Set Config** *(Parses external data rows into runtime execution tokens)*
* 🚀 **1. Create User (POST)** *(Injects fluid data values dynamically)*
* 🔍 **2. Get User Details (GET)** *(Fetches record listings)*
* 📝 **3. Update User (PUT)** *(Modifies active user profiles)*
* 🗑️ **4. Delete User (DELETE)** *(Removes tracking identities, verifying 204 No Content status)*
* 📊 **View Results Tree** *(Dashboard console logging network traffic logs)*





---

## Technical Implementations & Code Snippets

### 1. The Dynamic Dataset Layout (users.csv)

The external plain-text file structure stores credentials cleanly using standardized comma-separated values:

```csv
username,jobtitle
Ahmad,QA-Engineer
Sara,Automation-Lead
Zain,Security-Analyst

```

### 2. Parameterized POST Payload Block

The 1. Create User (POST) sampler body fields have been completely un-hardcoded, utilizing standardized JMeter runtime syntax tags:

```json
{
  "name": "${username}",
  "job": "${jobtitle}"
}

```

---

## Verification & Execution Instructions

To open, inspect, and run this assignment project locally on your machine, execute the following steps:

1. **Prerequisites:** Ensure you have Java 8 (or higher) and Apache JMeter installed on your desktop.
2. **Download Project Files:** Clone or download this repository, making sure that API_Testing_Assignment.jmx and users.csv remain stored in the **same folder** directory space.
3. **Open Project:** Launch the JMeter UI console interface panel, navigate to **File** $\rightarrow$ **Open**, and select the API_Testing_Assignment.jmx script layout file.
4. **Update File Path:** Click on the CSV Data Set Config element in the left sidebar tree panel. Click **Browse** next to the *Filename* field and point it directly to your locally downloaded copy of users.csv.
5. **Run Suite:** Select the View Results Tree node component, sweep old history logs using the **Clear All** double-broom toolbar icon element, and press the green **Start** play arrow button along the top execution ribbon panel to observe the full 12-step successful test execution chain.
