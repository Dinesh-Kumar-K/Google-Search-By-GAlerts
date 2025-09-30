```markdown
# Google Alerts Search Scraper

This document outlines the process and code for scraping Google Alerts for specific queries using Python.

## Setup and Imports

First, we import the necessary libraries. This includes libraries for making HTTP requests (`requests`), parsing HTML (`BeautifulSoup`), displaying progress bars (`tqdm`), handling time and dates (`time`, `datetime`, `pytz`), generating random numbers (`random`), data manipulation (`pandas`), and concurrent execution (`concurrent.futures.ThreadPoolExecutor`). We also use `fake-useragent` to generate realistic browser user agents.

```python
import requests
from bs4 import BeautifulSoup
from tqdm import tqdm
import time
import random
import pandas as pd

from concurrent.futures import ThreadPoolExecutor

from datetime import datetime
import pytz

from datetime import datetime;

def date_time() : return datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
```

### Fake User Agent Setup

We install the `fake-useragent` library and use it to generate random user agents for our requests, making them appear as if they are coming from real browsers.

```python
# fake user agent
!pip install fake-useragent
import random
from fake_useragent import UserAgent
ua = UserAgent()
```

We can check a random user agent:

```python
ua.random
```

## Article Extraction Function

The `extract_article_details` function takes HTML content and an ID, then uses BeautifulSoup to parse the HTML and extract details of articles. It looks for `<li>` elements with the class `result` and extracts the title, link, source, and snippet from the corresponding tags.

```python
def extract_article_details(html_content, id):
    """
    Extract all articles into a normalized flat list of dicts.
    Each dict has: title, link, source, snippet, type, id
    """
    soup = BeautifulSoup(html_content, 'html.parser')
    articles = []

    # Loop over all result items
    for res in soup.find_all('li', class_='result'):
        title_tag = res.find('a', class_='result_title_link')
        source_tag = res.find('div', class_='result_source')
        snippet_tag = res.find('span', class_='snippet')

        articles.append({
            "title": title_tag.get_text(strip=True) if title_tag else None,
            "link": title_tag['href'] if title_tag and title_tag.has_attr('href') else None,
            "source": source_tag.get_text(strip=True) if source_tag else None,
            "snippet": snippet_tag.get_text(strip=True) if snippet_tag else None,
            "id": id
        })

    # The original notebook seemed to only take the first article.
    # If you intend to extract all, you should return 'articles'.
    # For this conversion, we'll keep the original behavior of returning the first.
    return articles[0] if articles else None
```

## Request Headers and Cookies

The following sections define sample `cookies` and `headers` that can be used for making requests to Google. It's important to note that these are example values and may need to be updated or dynamically generated for production use.

```python
cookies = {
    '_ga': 'GA1.1-2.1625235450.1753157058',
    '_ga_B6XPBQ150N': 'GS2.1-2.s1756813703$o8$g1$t1756815298$j35$l0$h0',
    'HSID': 'Ac7J6u6AIar4PIwVU',
    'SSID': 'AC0ZoR3D4Hvie1iPs',
    'APISID': '-4paD45pbWqtEY7T/ANrnhr9cTAsRsH4qv',
    'SAPISID': 'HECeDFYGyOZzB-z0/AQJWnZLbFPReUdX1f',
    '__Secure-1PAPISID': 'HECeDFYGyOZzB-z0/AQJWnZLbFPReUdX1f',
    '__Secure-3PAPISID': 'HECeDFYGyOZzB-z0/AQJWnZLbFPReUdX1f',
    'OTZ': '8211395_34_34__34_',
    'SEARCH_SAMESITE': 'CgQI4p4B',
    'SID': 'g.a0000gg-IyNgLFbPK4upPTzSBuTt4VlomG9Zph10T_eevjzWRv1IMRr433X4-wphOy4ik-EmYAACgYKAQwSARQSFQHGX2MibxHZaexHJCyOptbhudmF4hoVAUF8yKq9bDrYUe09yjDzn79KSXDn0076',
    '__Secure-1PSID': 'g.a0000gg-IyNgLFbPK4upPTzSBuTt4VlomG9Zph10T_eevjzWRv1IE6KdbvLQAecV1ksGxoJsIQACgYKAcESARQSFQHGX2Mirz0Bj6ddth2Wie16HMewhhoVAUF8yKpJkdptR8yEV_mmZ3uWtKwn0076',
    '__Secure-3PSID': 'g.a0000gg-IyNgLFbPK4upPTzSBuTt4VlomG9Zph10T_eevjzWRv1I-_mLcoA0MOMIrgrhQ5G3twACgYKAS4SARQSFQHGX2MidHyngvqGS_UUGrm5UMeWxxoVAUF8yKqzgMXrlfq65zUBu__5OKck0076',
    'AEC': 'AVh_V2ih4g31esGG6vYcAE1BlcQOHVPlpagpfLzBJNtxcT1ApUYTNGU7lA',
    '__Secure-1PSIDTS': 'sidts-CjEB5H03P4z8WsCzC3Ygq7iywZJDFG7kpOM_dcvBUpM6OUXhxfNvA2ndQHycm2uA-RWeEAA',
    '__Secure-3PSIDTS': 'sidts-CjEB5H03P4z8WsCzC3Ygq7iywZJDFG7kpOM_dcvBUpM6OUXhxfNvA2ndQHycm2uA-RWeEAA',
    'NID': '525=PaCaq-R1pPYJix8-ViWwZN9WEKU_2lum6FnDywUDowFqEIToGeDQCtcAaJ9gKynZxUYo9iyNKUkgOApfLxwSJ7Ba5q9q2-4JYbEp9ZCUHoWmEtkpAzcCm1gaRxw6XEryl3nbFt1tyqPwedAnngei0I9HhvaWoA6pbf-8kVn7OApIFzMaZyWjvU7syyA31X0qs7i1VlsGRv7MYoIuDqIAWGSzi9w1bSx-JEZfQmC0ly11Wx3AWQYtHa4Dql0BYvij7GASCbd0X3Ct9ZXPJ1_2odxL0PFUih4UKPYSjIgqVTgfj_o5O3kpj8fdYUn_LWAyJsQN00Mk2WxIlclG9s7jW9VeTgwdtRNHiTIWm49KfviUczT953hw3iXs4em1ckNXI_PEj2EnmQMZO2GuwAw7xv9c3_x5NdARNR8XD9jYY9M3Csha4vpStz7V_6R_FfJ6XVNAk52GD3Nvs7dm3SjSWAJQTU3pPVtAH3WgWjdFRoEW6gtdFsoUwDMwS8wCChlsLq3mtFRuZMDAeWZDHuPPMcw_zqynwIY6QYwXK5z4PuVsxeql06Wl1WWtZbqsNu1_qYdqCdZN9JQqlUzK4g91mgIanOAz09hk9HZTG248WGTBhtk6v7I7TZB5NiJM2muhPLVfN8OPeLC6E6svQkciELcew1tBvgNjI9LhIyJt47dQ0usOW2JbpZsUsrV9kilRthyIvWcjFVYxR6ZHvv2_lNERz_iLNo6RVgvnt7L6UaQ6J6mf6UozPMya8Jwwfqh2jxukzzqXSBdtCkDvlFmdHdKPIeHDZ1KppAYtQNvvlYjMO4UoaLX6tjAIahSV7LeOtS_z08msuROhb-Z2nKevS7nEVM9NLRTVZvTs',
    'DV': 'EzIR67CxF89o0KXi2U5DAWKx5ZilkNljFs55AWIZ-AAAAKAZWSaDeYkufgAAANBSdRuTYlCKQQAAAHjU1yhfGuRCEQAAAC9J8aBqSijpBQAAAA',
    'SIDCC': 'AKEyXzUYvOY3AXkDmfYn8w8Jeb93QPqlY2TE0zusfsk3grrdu7kN6LkMilfUUXrkLEBmV5BOBjo',
    '__Secure-1PSIDCC': 'AKEyXzVsY_T1HEVaUEEvaW5r1qlc7E8k0uWwJou2C7MhpuK4aycHazx1Is0vQH3LOBbu7NFJvKcp',
    '__Secure-3PSIDCC': 'AKEyXzVjimFifgEkCwuW0241NTRGLSuQgJIuBpoDr9-bIc26ZDdTnQzWN847dHQ5B246RUaD-9o',
}

headers = {
    'accept': '*/*',
    'accept-language': 'en-US,en;q=0.9',
    'downlink': '5.25',
    'priority': 'u=1, i',
    'referer': 'https://www.google.com/alerts',
    'rtt': '250',
    'sec-ch-prefers-color-scheme': 'light',
    'sec-ch-ua': '"Not;A=Brand";v="99", "Google Chrome";v="139", "Chromium";v="139"',
    'sec-ch-ua-arch': '"x86"',
    'sec-ch-ua-bitness': '"64"',
    'sec-ch-ua-form-factors': '"Desktop"',
    'sec-ch-ua-full-version': '"139.0.7258.155"',
    'sec-ch-ua-full-version-list': '"Not;A=Brand";v="99.0.0.0", "Google Chrome";v="139.0.7258.155", "Chromium";v="139.0.7258.155"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-model': '""',
    'sec-ch-ua-platform': '"Windows"',
    'sec-ch-ua-platform-version': '"19.0.0"',
    'sec-ch-ua-wow64': '?0',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/139.0.0.0 Safari/537.36',
    'x-browser-channel': 'stable',
    'x-browser-copyright': 'Copyright 2025 Google LLC. All rights reserved.',
    'x-browser-validation': 'XPdmRdCCj2OkELQ2uovjJFk6aKA=',
    'x-browser-year': '2025',
    'x-client-data': 'CIy2yQEIprbJAQipncoBCLT2ygEIlKHLAQiFoM0BCL2DzwEI/4PPAQixhc8BCLeFzwEI+IXPAQj+hc8BCOKGzwEIkIfPARjs7c4BGM2CzwE=',
    }
```

A random choice from the `fake-useragent` is also used:

```python
random.choice([0,3,4,])
```

```python
def random_browser():
    random_browser = random.choice(ua.data_browsers)
    return random_browser
```

```python
random_browser()
```

A dictionary merge example (though not directly used in the main logic):

```python
{'sd':'fd'} | {'s':'fd'}
```

## Google Alerts Search Function

The `google_alerts_search` function is the core of the scraper. It constructs a request to the Google Alerts preview API, using a dynamic `params` dictionary based on the provided query and email. It then calls `extract_article_details` to process the response.

**Note:** The `cookies` parameter in the `requests.get` call is set to `None` in the provided code. If you intend to use the `cookies` defined earlier, you should pass them to this argument.

```python
import requests
import json

def google_alerts_search(query, email, id):
    # Note: The user-agent here is dynamic, overriding the static headers if needed.
    headers = {
    'accept': '*/*',
    'accept-language': 'en-US,en;q=0.9',
    'priority': 'u=1, i',
    'referer': 'https://www.google.com/alerts',
    'sec-ch-ua': '"Chromium";v="140", "Not=A?Brand";v="24", "Google Chrome";v="140"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"macOS"',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'user-agent': ua.random, # Using dynamic user agent
    'x-browser-channel': 'stable',
    'x-browser-copyright': 'Copyright 2025 Google LLC. All rights reserved.',
    'x-browser-validation': 'jFliu1AvGMEE7cpr93SSytkZ8D4=',
    'x-browser-year': '2025',
    'x-client-data': 'CPiKywE='
    }

    """
    Preview Google Alerts results for a query.

    Args:
        query (str): The search query (e.g., "apple CEO linkedin").
        email (str): The Google account email tied to Alerts.
        id (int): An identifier for the search result.

    Returns:
        dict: Dictionary containing article details, or None if no articles found.
    """

    # Build the params dynamically (simplified from your captured one)
    params = {
        "params": json.dumps([
            None,
            [
                None, None, None,
                [None, query, "com", [None, "en", "US"], None, None, None, 0, 1],
                None,
                3,
                [
                    [None, 1, email, [None, None, 12], 2, "en-US",
                     None, None, None, None, None, "0", None, None, "AB2Xq4hcilCERh73EFWJVHXx-io2lhh1EhC8UD8"]
                ],
                None, None, [2, 1]
            ],
            0
        ])
    }

    url = "https://www.google.com/alerts/preview"
    # Note: Passing 'cookies=None' explicitly. If you have valid cookies, pass them here.
    resp = requests.get(url, params=params, cookies=None, headers=headers)

    # print(resp.text) # Uncomment for debugging

    try:
        return extract_article_details(resp.text, id)
    except Exception as e:
        print(f"Error extracting details for query '{query}' with id {id}: {e}")
        return None
```

## Example Search

Here's how to use the `google_alerts_search` function with a sample query:

```python
results = google_alerts_search(
    query="google",
    email="support-in@google.com",
    id=0
)

print(results)
```

The `results` variable will hold the details of the first article found, or `None`.

```python
results
```

## Data Loading and Preparation

This section demonstrates loading data from an Excel file into a pandas DataFrame and preparing it for searching.

```python
input_df = pd.read_excel('/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/cb bing.xlsx')
input_df['refer_id'] = input_df.index
```

We inspect the columns of the DataFrame:

```python
input_df.columns
```

A new 'query' column is created from the 'Company ulr cleaned' column:

```python
input_df['query'] = (
    input_df['Company ulr cleaned'].astype(str)
)
```

A subset of the DataFrame is created for testing:

```python
test_input_df = input_df[0:]
```

We check the shape of the test DataFrame:

```python
test_input_df.shape
```

We access the first query from the DataFrame:

```python
input_df['query'][0]
```

The `google_alerts_search` function is referenced:

```python
google_alerts_search
```

We extract lists of queries and their corresponding IDs:

```python
queries = list(test_input_df['query'])
ids = list(test_input_df['refer_id'])
```

We check the length of the IDs list:

```python
len(ids)
```

## Concurrent Search Execution

To speed up the process, we use `ThreadPoolExecutor` to perform searches concurrently. A `worker` function is defined to call `google_alerts_search` for each query and ID.

```python
from concurrent.futures import ThreadPoolExecutor

def worker(query, id):
    return google_alerts_search(
        query=query,
        email=f"support-in@google.com", # Using a placeholder email, replace with actual if needed
        id=id
    )

from concurrent.futures import ThreadPoolExecutor
from tqdm import tqdm

with ThreadPoolExecutor(max_workers=5) as executor:
    collect_result = list(
        tqdm(
            executor.map(worker, queries, ids),
            total=len(queries)
        )
    )
```

We check the number of results collected:

```python
len(collect_result)
```

Empty results are filtered out:

```python
collect_result_flat = [item for item in collect_result if item]
```

The flat list of results is converted into a pandas DataFrame:

```python
collect_result_df = pd.DataFrame(collect_result_flat)
```

We display the resulting DataFrame:

```python
collect_result_df
```

## Link Cleaning

A helper function `clean_link` is defined to extract the actual URL from a Google search result URL, which often contains `url=` and `&` parameters.

```python
def clean_link(url):
    return url.split('url=')[1].split('&')[0]
```

We check for missing values in the DataFrame:

```python
collect_result_df.isna().sum()
```

The `clean_link` function is applied to the 'link' column to create a new 'URL' column:

```python
collect_result_df['URL'] = collect_result_df['link'].apply(lambda x: clean_link(x) if not pd.isna(x) else x)
```

We get the current date and time:

```python
date_time()
```

We filter the DataFrame to show rows with valid URLs:

```python
collect_result_df[collect_result_df['URL'].notna()]
```

## Merging Results

Finally, the original input DataFrame (`input_df`) is merged with the scraped results DataFrame (`collect_result_df`) based on the `refer_id` and `id` columns.

```python
main_df = pd.merge(input_df, collect_result_df, left_on='refer_id', right_on='id', how='left')
```

The merged DataFrame is displayed:

```python
main_df
```

The following line (commented out) shows how you could save the merged DataFrame to an Excel file with a timestamp:

```python
# main_df.to_excel(f'/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/Linkedin_URLs_Scraped_From_GoogleSearch_result_{date_time()}.xlsx')
```

An empty cell for potential further processing:

```python
#
```
```

---

```markdown
# Google Alerts Scraping Script

This notebook demonstrates how to use Python to scrape data from Google Alerts by programmatically interacting with the Google Alerts preview API.

## 1. Imports and Setup

First, we import necessary libraries and define some utility functions.

```python
import requests
from bs4 import BeautifulSoup
from tqdm import tqdm
import time
import random
import pandas as pd

from concurrent.futures import ThreadPoolExecutor

from datetime import datetime
import pytz

def date_time() : return datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
```

We also set up a way to generate fake user agents to mimic real browser requests.

```python
# Install fake-useragent library if not already installed
# !pip install fake-useragent
import random
from fake_useragent import UserAgent
ua = UserAgent()

# Display a random user agent
ua.random
```

## 2. Article Extraction Function

This function parses the HTML content returned by the Google Alerts preview API and extracts details for each article found.

```python
def extract_article_details(html_content, id):
    """
    Extracts article details from HTML content.

    Args:
        html_content (str): The HTML content from the Google Alerts preview page.
        id (int): A unique identifier for the search query.

    Returns:
        dict: A dictionary containing the details of the first article found,
              or None if no articles are found or an error occurs.
              The dictionary includes: 'title', 'link', 'source', 'snippet', 'id'.
    """
    soup = BeautifulSoup(html_content, 'html.parser')
    articles = []

    # Loop over all result items, looking for list items with class 'result'
    for res in soup.find_all('li', class_='result'):
        title_tag = res.find('a', class_='result_title_link')
        source_tag = res.find('div', class_='result_source')
        snippet_tag = res.find('span', class_='snippet')

        articles.append({
            "title": title_tag.get_text(strip=True) if title_tag else None,
            "link": title_tag['href'] if title_tag and title_tag.has_attr('href') else None,
            "source": source_tag.get_text(strip=True) if source_tag else None,
            "snippet": snippet_tag.get_text(strip=True) if snippet_tag else None,
            "id": id
        })

    # Return the first article found, or an empty list if none
    return articles[0] if articles else None
```

## 3. Authentication and Headers

To make requests to Google, we need to include specific cookies and headers. The provided cookies and headers are examples and may need to be updated based on your current browser session or Google's API changes.

```python
# Example cookies (replace with your actual cookies if needed)
cookies = {
    '_ga': 'GA1.1-2.1625235450.1753157058',
    '_ga_B6XPBQ150N': 'GS2.1-2.s1756813703$o8$g1$t1756815298$j35$l0$h0',
    'HSID': 'Ac7J6u6AIar4PIwVU',
    'SSID': 'AC0ZoR3D4Hvie1iPs',
    'APISID': '-4paD45pbWqtEY7T/ANrnhr9cTAsRsH4qv',
    'SAPISID': 'HECeDFYGyOZzB-z0/AQJWnZLbFPReUdX1f',
    '__Secure-1PAPISID': 'HECeDFYGyOZzB-z0/AQJWnZLbFPReUdX1f',
    '__Secure-3PAPISID': 'HECeDFYGyOZzB-z0/AQJWnZLbFPReUdX1f',
    'OTZ': '8211395_34_34__34_',
    'SEARCH_SAMESITE': 'CgQI4p4B',
    'SID': 'g.a0000gg-IyNgLFbPK4upPTzSBuTt4VlomG9Zph10T_eevjzWRv1IMRr433X4-wphOy4ik-EmYAACgYKAQwSARQSFQHGX2MibxHZaexHJCyOptbhudmF4hoVAUF8yKq9bDrYUe09yjDzn79KSXDn0076',
    '__Secure-1PSID': 'g.a0000gg-IyNgLFbPK4upPTzSBuTt4VlomG9Zph10T_eevjzWRv1IE6KdbvLQAecV1ksGxoJsIQACgYKAcESARQSFQHGX2Mirz0Bj6ddth2Wie16HMewhhoVAUF8yKpJkdptR8yEV_mmZ3uWtKwn0076',
    '__Secure-3PSID': 'g.a0000gg-IyNgLFbPK4upPTzSBuTt4VlomG9Zph10T_eevjzWRv1I-_mLcoA0MOMIrgrhQ5G3twACgYKAS4SARQSFQHGX2MidHyngvqGS_UUGrm5UMeWxxoVAUF8yKqzgMXrlfq65zUBu__5OKck0076',
    'AEC': 'AVh_V2ih4g31esGG6vYcAE1BlcQOHVPlpagpfLzBJNtxcT1ApUYTNGU7lA',
    '__Secure-1PSIDTS': 'sidts-CjEB5H03P4z8WsCzC3Ygq7iywZJDFG7kpOM_dcvBUpM6OUXhxfNvA2ndQHycm2uA-RWeEAA',
    '__Secure-3PSIDTS': 'sidts-CjEB5H03P4z8WsCzC3Ygq7iywZJDFG7kpOM_dcvBUpM6OUXhxfNvA2ndQHycm2uA-RWeEAA',
    'NID': '525=PaCaq-R1pPYJix8-ViWwZN9WEKU_2lum6FnDywUDowFqEIToGeDQCtcAaJ9gKynZxUYo9iyNKUkgOApfLxwSJ7Ba5q9q2-4JYbEp9ZCUHoWmEtkpAzcCm1gaRxw6XEryl3nbFt1tyqPwedAnngei0I9HhvaWoA6pbf-8kVn7OApIFzMaZyWjvU7syyA31X0qs7i1VlsGRv7MYoIuDqIAWGSzi9w1bSx-JEZfQmC0ly11Wx3AWQYtHa4Dql0BYvij7GASCbd0X3Ct9ZXPJ1_2odxL0PFUih4UKPYSjIgqVTgfj_o5O3kpj8fdYUn_LWAyJsQN00Mk2WxIlclG9s7jW9VeTgwdtRNHiTIWm49KfviUczT953hw3iXs4em1ckNXI_PEj2EnmQMZO2GuwAw7xv9c3_x5NdARNR8XD9jYY9M3Csha4vpStz7V_6R_FfJ6XVNAk52GD3Nvs7dm3SjSWAJQTU3pPVtAH3WgWjdFRoEW6gtdFsoUwDMwS8wCChlsLq3mtFRuZMDAeWZDHuPPMcw_zqynwIY6QYwXK5z4PuVsxeql06Wl1WWtZbqsNu1_qYdqCdZN9JQqlUzK4g91mgIanOAz09hk9HZTG248WGTBhtk6v7I7TZB5NiJM2muhPLVfN8OPeLC6E6svQkciELcew1tBvgNjI9LhIyJt47dQ0usOW2JbpZsUsrV9kilRthyIvWcjFVYxR6ZHvv2_lNERz_iLNo6RVgvnt7L6UaQ6J6mf6UozPMya8Jwwfqh2jxukzzqXSBdtCkDvlFmdHdKPIeHDZ1KppAYtQNvvlYjMO4UoaLX6tjAIahSV7LeOtS_z08msuROhb-Z2nKevS7nEVM9NLRTVZvTs',
    'DV': 'EzIR67CxF89o0KXi2U5DAWKx5ZilkNljFs55AWIZ-AAAAKAZWSaDeYkufgAAANBSdRuTYlCKQQAAAHjU1yhfGuRCEQAAAC9J8aBqSijpBQAAAA',
    'SIDCC': 'AKEyXzUYvOY3AXkDmfYn8w8Jeb93QPqlY2TE0zusfsk3grrdu7kN6LkMilfUUXrkLEBmV5BOBjo',
    '__Secure-1PSIDCC': 'AKEyXzVsY_T1HEVaUEEvaW5r1qlc7E8k0uWwJou2C7MhpuK4aycHazx1Is0vQH3LOBbu7NFJvKcp',
    '__Secure-3PSIDCC': 'AKEyXzVjimFifgEkCwuW0241NTRGLSuQgJIuBpoDr9-bIc26ZDdTnQzWN847dHQ5B246RUaD-9o',
}

# Example headers (these are often dynamically generated by browsers)
headers = {
    'accept': '*/*',
    'accept-language': 'en-US,en;q=0.9',
    'downlink': '5.25',
    'priority': 'u=1, i',
    'referer': 'https://www.google.com/alerts',
    'rtt': '250',
    'sec-ch-prefers-color-scheme': 'light',
    'sec-ch-ua': '"Not;A=Brand";v="99", "Google Chrome";v="139", "Chromium";v="139"',
    'sec-ch-ua-arch': '"x86"',
    'sec-ch-ua-bitness': '"64"',
    'sec-ch-ua-form-factors': '"Desktop"',
    'sec-ch-ua-full-version': '"139.0.7258.155"',
    'sec-ch-ua-full-version-list': '"Not;A=Brand";v="99.0.0.0", "Google Chrome";v="139.0.7258.155", "Chromium";v="139.0.7258.155"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-model': '""',
    'sec-ch-ua-platform': '"Windows"',
    'sec-ch-ua-platform-version': '"19.0.0"',
    'sec-ch-ua-wow64': '?0',
    'sec-fetch-dest': 'empty',
    'sec-fetch-mode': 'cors',
    'sec-fetch-site': 'same-origin',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/139.0.0.0 Safari/537.36',
    'x-browser-channel': 'stable',
    'x-browser-copyright': 'Copyright 2025 Google LLC. All rights reserved.',
    'x-browser-validation': 'XPdmRdCCj2OkELQ2uovjJFk6aKA=',
    'x-browser-year': '2025',
    'x-client-data': 'CIy2yQEIprbJAQipncoBCLT2ygEIlKHLAQiFoM0BCL2DzwEI/4PPAQixhc8BCLeFzwEI+IXPAQj+hc8BCOKGzwEIkIfPARjs7c4BGM2CzwE=',
    }
```

## 4. Google Alerts Search Function

This function makes the actual request to the Google Alerts preview API.

```python
import requests
import json

def google_alerts_search(query, email, id):
    """
    Previews Google Alerts results for a given query.

    Args:
        query (str): The search query (e.g., "apple CEO linkedin").
        email (str): The Google account email tied to Alerts.
        id (int): A unique identifier for the search query.

    Returns:
        dict: A dictionary containing the details of the first article found,
              or None if no articles are found or an error occurs.
    """
    # Dynamically generated headers to mimic a browser request
    # Note: The user-agent is randomized using the 'ua' object.
    current_headers = {
        'accept': '*/*',
        'accept-language': 'en-US,en;q=0.9',
        'downlink': '5.25',
        'priority': 'u=1, i',
        'referer': 'https://www.google.com/alerts',
        'rtt': '250',
        'sec-ch-prefers-color-scheme': 'light',
        'sec-ch-ua': '"Not;A=Brand";v="99", "Google Chrome";v="139", "Chromium";v="139"',
        'sec-ch-ua-arch': '"x86"',
        'sec-ch-ua-bitness': '"64"',
        'sec-ch-ua-form-factors': '"Desktop"',
        'sec-ch-ua-full-version': '"139.0.7258.155"',
        'sec-ch-ua-full-version-list': '"Not;A=Brand";v="99.0.0.0", "Google Chrome";v="139.0.7258.155", "Chromium";v="139.0.7258.155"',
        'sec-ch-ua-mobile': '?0',
        'sec-ch-ua-model': '""',
        'sec-ch-ua-platform': '"Windows"',
        'sec-ch-ua-platform-version': '"19.0.0"',
        'sec-ch-ua-wow64': '?0',
        'sec-fetch-dest': 'empty',
        'sec-fetch-mode': 'cors',
        'sec-fetch-site': 'same-origin',
        'user-agent': ua.random, # Use a random user agent
        'x-browser-channel': 'stable',
        'x-browser-copyright': 'Copyright 2025 Google LLC. All rights reserved.',
        'x-browser-validation': 'XPdmRdCCj2OkELQ2uovjJFk6aKA=',
        'x-browser-year': '2025',
        'x-client-data': 'CIy2yQEIprbJAQipncoBCLT2ygEIlKHLAQiFoM0BCL2DzwEI/4PPAQixhc8BCLeFzwEI+IXPAQj+hc8BCOKGzwEIkIfPARjs7c4BGM2CzwE=',
    }

    # The 'params' are constructed based on observed Google Alerts preview API calls.
    # This structure is specific to how Google formats its requests for alerts.
    params = {
        "params": json.dumps([
            None,
            [
                None, None, None,
                [None, query, "com", [None, "en", "US"], None, None, None, 0, 1],
                None,
                3,
                [
                    [None, 1, email, [None, None, 12], 2, "en-US",
                     None, None, None, None, None, "0", None, None, "AB2Xq4hcilCERh73EFWJVHXx-io2lhh1EhC8UD8"]
                ],
                None, None, [2, 1]
            ],
            0
        ])
    }

    url = "https://www.google.com/alerts/preview"

    try:
        # Make the GET request to the Google Alerts preview URL
        resp = requests.get(url, params=params, cookies=cookies, headers=current_headers)
        resp.raise_for_status() # Raise an exception for bad status codes (4xx or 5xx)

        # Extract article details from the response text
        return extract_article_details(resp.text, id)
    except requests.exceptions.RequestException as e:
        print(f"Error during request for query '{query}': {e}")
        return None
    except Exception as e:
        print(f"Error processing response for query '{query}': {e}")
        return None

```

## 5. Testing the Search Function

Here's a simple test to see if the `google_alerts_search` function works.

```python
# Example usage:
results = google_alerts_search(
    query="google",
    email="support-in@google.com", # This email is likely a placeholder; use your actual Google email
    id=0
)

print(results)
```

The `results` variable will hold the details of the first relevant article found for the query "google".

```python
# Displaying the results variable
results
```

## 6. Batch Processing with Pandas and ThreadPoolExecutor

This section shows how to process a list of queries efficiently using multiple threads.

First, we load data from a CSV file into a pandas DataFrame. This DataFrame is assumed to contain company URLs and other relevant information.

```python
# Load data from a CSV file
# Replace '/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/missin_2384_4k_Linkedin_URLs_Scraped_From_GoogleSearch_result_2025-09-10_11-55-45.csv' with your actual file path.
try:
    input_df = pd.read_csv('/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/missin_2384_4k_Linkedin_URLs_Scraped_From_GoogleSearch_result_2025-09-10_11-55-45.csv')
    input_df['refer_id'] = input_df.index # Add an index as a reference ID
    print("DataFrame loaded successfully.")
except FileNotFoundError:
    print("Error: Input CSV file not found. Please check the file path.")
    input_df = pd.DataFrame() # Create an empty DataFrame to avoid further errors
```

We then create a new 'query' column by combining company URLs with "crunchbase.com". This is used to generate targeted Google Alerts.

```python
if not input_df.empty:
    input_df['query'] = (
        input_df['Company ulr cleaned'].astype(str) + " + " +
        "crunchbase.com"
    )
    print("Query column created.")
else:
    print("Skipping query column creation as input_df is empty.")

# Display the shape of the input DataFrame
print(f"Input DataFrame shape: {input_df.shape}")

# Display the first query generated
if not input_df.empty and 'query' in input_df.columns:
    print(f"Example query: {input_df['query'][0]}")
else:
    print("No queries to display.")
```

Next, we prepare the list of queries and their corresponding IDs for parallel processing.

```python
# Ensure input_df is not empty before proceeding
if not input_df.empty and 'query' in input_df.columns and 'refer_id' in input_df.columns:
    queries = list(input_df['query'])
    ids = list(input_df['refer_id'])
    print(f"Number of queries to process: {len(queries)}")
    print(f"Number of IDs: {len(ids)}")
else:
    print("Input DataFrame is empty or missing required columns. Skipping query preparation.")
    queries = []
    ids = []
```

We then use `ThreadPoolExecutor` to run the `google_alerts_search` function concurrently for all queries. `tqdm` is used to display a progress bar.

```python
# Initialize an empty list to store results
collect_result = []

# Proceed only if there are queries to process
if queries:
    # Define a worker function that calls google_alerts_search
    def worker(query, id):
        return google_alerts_search(
            query=query,
            email="support-in@google.com", # Replace with your Google email if necessary
            id=id
        )

    # Use ThreadPoolExecutor for parallel execution
    with ThreadPoolExecutor(max_workers=10) as executor:
        # map applies the worker function to each item in queries and ids concurrently
        # tqdm wraps the map object to show progress
        collect_result = list(
            tqdm(
                executor.map(worker, queries, ids),
                total=len(queries),
                desc="Scraping Google Alerts"
            )
        )
    print(f"Scraping complete. Collected {len(collect_result)} results.")
else:
    print("No queries to process. Skipping scraping.")
```

## 7. Data Cleaning and Merging

After collecting the results, we flatten the list and convert it into a DataFrame for further processing.

```python
# Filter out None results and flatten the list
collect_result_flat = [item for item in collect_result if item is not None]

# Convert the flat list of dictionaries into a pandas DataFrame
collect_result_df = pd.DataFrame(collect_result_flat)

print(f"DataFrame of collected results created with shape: {collect_result_df.shape}")
```

We define a helper function to clean the URLs extracted from the 'link' column, as they often contain redirect parameters.

```python
def clean_link(url):
    """
    Cleans a URL by extracting the actual target URL from a Google redirect.
    Assumes the URL format contains 'url=' followed by the target URL,
    and the target URL ends before the next '&'.
    """
    if pd.isna(url):
        return None
    try:
        # Split the URL at 'url=' and take the second part
        # Then split that part at '&' and take the first part
        return url.split('url=')[1].split('&')[0]
    except (IndexError, AttributeError):
        # Return the original URL if cleaning fails or it's not in the expected format
        return url

# Apply the cleaning function to the 'link' column to create a new 'URL' column
if not collect_result_df.empty and 'link' in collect_result_df.columns:
    collect_result_df['URL'] = collect_result_df['link'].apply(clean_link)
    print("URL cleaning applied.")
else:
    print("Collected results DataFrame is empty or missing 'link' column. Skipping URL cleaning.")

# Display the number of missing values in the collected results DataFrame
if not collect_result_df.empty:
    print("Missing values in collected results DataFrame:")
    print(collect_result_df.isna().sum())
else:
    print("Collected results DataFrame is empty.")
```

Finally, we merge the original `input_df` with the `collect_result_df` based on the `refer_id` to associate the scraped alert data with the original company information.

```python
# Merge the original input DataFrame with the scraped results DataFrame
if not input_df.empty and not collect_result_df.empty and 'refer_id' in input_df.columns and 'id' in collect_result_df.columns:
    main_df = pd.merge(input_df, collect_result_df, left_on='refer_id', right_on='id', how='left')
    print(f"Main DataFrame created after merging with shape: {main_df.shape}")
else:
    print("Input DataFrame or collected results DataFrame is empty, or missing required merge columns. Skipping merge.")
    main_df = pd.DataFrame() # Create an empty DataFrame if merge fails

# Displaying the shape of the final merged DataFrame
if not main_df.empty:
    print(f"Final merged DataFrame shape: {main_df.shape}")
else:
    print("Main DataFrame is empty.")
```

## 8. Saving Results

The code includes commented-out lines for saving the results to Excel or CSV files. You can uncomment these to save your scraped data.

```python
# Example of saving the cleaned URLs to an Excel file
# current_datetime = date_time()
# if not collect_result_df.empty and 'URL' in collect_result_df.columns:
#     try:
#         collect_result_df[collect_result_df['URL'].notna()].to_excel(
#             f'/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/1.7k_4k_Linkedin_URLs_Scraped_From_GoogleSearch_result_{current_datetime}.xlsx'
#         )
#         print(f"Cleaned URLs saved to Excel: data/1.7k_4k_Linkedin_URLs_Scraped_From_GoogleSearch_result_{current_datetime}.xlsx")
#     except Exception as e:
#         print(f"Error saving cleaned URLs to Excel: {e}")
# else:
#     print("No cleaned URLs to save or DataFrame is empty.")

# Example of saving companies that had no scraped URLs
# current_datetime = date_time()
# if not main_df.empty and 'URL' in main_df.columns:
#     try:
#         main_df[main_df['URL'].isna()][['company_name', 'Company ulr cleaned', 'refer_id']].to_csv(
#             f'/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/missin_2384_4k_Linkedin_URLs_Scraped_From_GoogleSearch_result_{current_datetime}.csv'
#         )
#         print(f"Companies with missing URLs saved to CSV: data/missin_2384_4k_Linkedin_URLs_Scraped_From_GoogleSearch_result_{current_datetime}.csv")
#     except Exception as e:
#         print(f"Error saving companies with missing URLs to CSV: {e}")
# else:
#     print("Main DataFrame is empty or missing URL column. No missing URLs to save.")

# Example of saving the entire merged DataFrame to Excel
# current_datetime = date_time()
# if not main_df.empty:
#     try:
#         main_df.to_excel(
#             f'/content/drive/MyDrive/Company Project/Google Search By GAlerts /data/Linkedin_URLs_Scraped_From_GoogleSearch_result_{current_datetime}.xlsx'
#         )
#         print(f"Full merged data saved to Excel: data/Linkedin_URLs_Scraped_From_GoogleSearch_result_{current_datetime}.xlsx")
#     except Exception as e:
#         print(f"Error saving full merged DataFrame to Excel: {e}")
# else:
#     print("Main DataFrame is empty. Nothing to save.")
```
```