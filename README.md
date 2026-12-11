# Python-StrapiCMS
Python with Strapi CMS

Steps to do Daily automation NAV task of approx 1000 data import in cms through Stapi with Python script.

1. Maping of Excel sheet column and Strapi CMS content type fields
Strapi fields	Excel sheet coulmn
	
AMC             AMC     
Scheme	        Scheme          
Plan	        Plan
SchemeCode	Scheme Code
PlanCode	Plan Code
NavValue        NAV
Date	        Date

2. create python env and run this command pip install pandas openpyxl requests
3. In your Strapi 5 Admin Panel: Settings → API Tokens → Create new API Token.
4. Save this file in your project directory (e.g., /home/gomesh/nav_importer/import_nav.py)
-------------------
import logging
import os
import pandas as pd
import requests

# ==========================================
# CONFIGURATION (Update these 3 values)
# ==========================================
BASE_DIR = "/home/gomesh/nav_importer"  # Use full absolute path
EXCEL_FILE = os.path.join(BASE_DIR, "navdata101226.xlsx")
LOG_FILE = os.path.join(BASE_DIR, "nav_import.log")

STRAPI_URL = (
    "http://localhost:1337/api/navdata"  # e.g., /api/nav-records
)
API_TOKEN = "87d8cfab56fae061752d85a6dfe2e0ba541b0acd16d69921e76180403bfddf4e9b9bc735ff877292bcd36f2f5c871a23e0d7a048029e6b29a21ed0ee87d8bf899eee996c9f66b051a65f1df2d917db46bf9786c7556013e5b8517a8e1283dfdc9f34341f3818ad8c7aee1d8b77d8a5da652bd7c135b7255cf137115e322a984f"

# ==========================================

logging.basicConfig(
    filename=LOG_FILE,
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
)

# Exact mapping: "Excel Column": ("Strapi Field", "Type")
COLUMN_MAP = {
    "AMC": ("AMC", "string"),
    "Scheme": ("Scheme", "string"),
    "Plan": ("Plan", "string"),
    "Scheme Code": ("SchemeCode", "string"),
    "Plan Code": ("PlanCode", "string"),
    "NAV": ("NavValue", "string"),
    "Date": ("Date", "string"),
}


def clean_value(val, field_type):
    if pd.isna(val) or str(val).strip() == "":
        return None
    if field_type == "string":
        # Remove trailing .0 if Excel read numeric codes as floats
        text = str(val).strip()
        return text[:-2] if text.endswith(".0") else text
    if field_type == "float":
        return float(val)
    if field_type == "date":
        return pd.to_datetime(val).strftime("%Y-%m-%d")
    return val


def validate_columns(df):
    missing = [col for col in COLUMN_MAP if col not in df.columns]
    if missing:
        raise ValueError(f"Missing expected Excel columns: {missing}")


def import_excel_to_strapi():
    if not os.path.exists(EXCEL_FILE):
        logging.error(f"File not found: {EXCEL_FILE}")
        return

    logging.info("Starting daily NAV import...")
    df = pd.read_excel(EXCEL_FILE)
    validate_columns(df)

    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json",
    }

    created, updated, failed = 0, 0, 0

    with requests.Session() as session:
        session.headers.update(headers)

        for idx, row in df.iterrows():
            excel_row_num = idx + 2
            try:
                # Build Strapi v5 payload
                data_payload = {}
                for excel_col, (strapi_field, f_type) in COLUMN_MAP.items():
                    data_payload[strapi_field] = clean_value(
                        row[excel_col], f_type
                    )

                # Skip empty rows
                if not data_payload["SchemeCode"] or not data_payload["Date"]:
                    logging.warning(
                        f"Row {excel_row_num} skipped: missing SchemeCode or Date."
                    )
                    continue

                # Check if record already exists for (SchemeCode + PlanCode + Date)
                params = {
                    "filters[SchemeCode][$eq]": data_payload["SchemeCode"],
                    "filters[Date][$eq]": data_payload["Date"],
                    "status": "published",
                }
                if data_payload["PlanCode"]:
                    params["filters[PlanCode][$eq]"] = data_payload["PlanCode"]

                check_res = session.get(STRAPI_URL, params=params)
                existing = (
                    check_res.json().get("data", []) if check_res.ok else []
                )

                if existing:
                    # Strapi v5 uses string documentId for PUT updates
                    doc_id = existing[0]["documentId"]
                    res = session.put(
                        f"{STRAPI_URL}/{doc_id}", json={"data": data_payload}
                    )
                    if res.ok:
                        updated += 1
                    else:
                        failed += 1
                        logging.error(
                            f"Row {excel_row_num} update failed: {res.status_code} - {res.text}"
                        )
                else:
                    # Create new entry
                    res = session.post(STRAPI_URL, json={"data": data_payload})
                    if res.ok:
                        created += 1
                    else:
                        failed += 1
                        logging.error(
                            f"Row {excel_row_num} create failed: {res.status_code} - {res.text}"
                        )

            except Exception as e:
                failed += 1
                logging.error(f"Row {excel_row_num} exception: {str(e)}")

    logging.info(
        f"Completed | Total: {len(df)} | Created: {created} | Updated: {updated} | Failed: {failed}"
    )


if __name__ == "__main__":
    import_excel_to_strapi()
------------------------------------------------------------------------
5. Schedule Daily Execution (10:00 PM – 10:30 PM) setup cron for this automation
(a)on SSh
   timedatectl
(b)on SSH
   sudo crontab -e
(c)on ssh
   06 19 * * * /home/gomesh/Documents/venv/bin/python /home/gomesh/nav_importer/import_nav.py >> /home/gomesh/nav_importer/cron.log 2>&1
   
Done successfully in local strapi setup http://localhost:1337/api/navdata

