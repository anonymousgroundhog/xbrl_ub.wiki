# Setting up your XBRL US account
Sign up for your account at [Signup Link](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fxbrl.us%2Fregister&data=05%7C01%7Cspsander%40g-mail.buffalo.edu%7C12207c2a7de04e76a4a808db8d31dcc2%7C96464a8af8ed40b199e25f6b50a20250%7C0%7C0%7C638259017512271064%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=Czm%2BzS2P7x%2Fgp%2FcIgWgLG6Z3TiRyBQqQ6LDbPn5RrPI%3D&reserved=0)

# Getting Started
To use the XBRL API, you must create a credential by going to [Link](https://xbrl.us/home/use/xbrl-api/access-token/) and clicking on `Create Client`.

Note the `Client ID` and `Client Secret`.

# Preliminary Setup
To follow the rest of this tutorial, you must have a file named `login_cred.json`. 

This file can be found at [link](https://github.com/anonymousgroundhog/xbrl_ub/blob/main/login_cred.json).

You must edit this file in either Notepad or an equivalent text editor. 

In this file, you must put your XBRL US email address on line 4 and replace `username@buffalo.edu` with your email.
Next, on line 5, `password`, you must put the password for your account in the empty quotations.

Next, on line 2, `client_id`, you must put the client ID within the empty quotations.
Also, on line 3, `client_secret`, you will do the same for the client secret.

This file must be uploaded to the google collab environment whenever you interact with the Python code you are about to generate.
This can be accomplished by clicking on `Files` in the left ribbon and dragging the file onto the `Files` region.
# Gathering XBRL Data through XBRL US
To interact with XBRL, you will need to use Python. 

I suggest using Google Colab. 

Go to Google Colab at the following [link](https://colab.research.google.com/).

Google Colab is a notebook environment that will allow you to use Python immediately without any setup required. However, you will need to use a Gmail account.


## Required Python Libraries
You will need to import the following libraries to follow this tutorial:
* os, re, sys (to work with operating system and text)
* json (to read a popular data representation format, JSON)
* requests (to handle HTTP (web) requests)
* pandas as pd (for tabular manipulation and computation)
* numpy as np (for numerical computations)
* getpass (to interactively request password input for a user)

To import the libraries above, copy the following code into your Google Colab cell:
```python
import os, re, sys
import json
import requests
import pandas as pd
import numpy as np
import getpass 
```
## Authentication
You will need some authentication to interact with the XBRL US data. This can be accomplished by using the following code:
```python
CREDENTIAL_TYPE = 'LOCAL'
# the following code generates an access token for XBRL US API

if CREDENTIAL_TYPE == 'TEMP':
    user_email = "spsander@buffalo.edu"
    access_token = requests.get('https://tdekok-xbrlapi.builtwithdark.com/gettoken?platform=aaa-{}'.format(user_email)).text.replace('"', "")
elif CREDENTIAL_TYPE in ['LOCAL', 'CLOUD']:
    endpoint = 'https://api.xbrl.us'
    endpoint_auth = endpoint + '/oauth2/token'

    if CREDENTIAL_TYPE == 'LOCAL':
        with open('login_cred.json', 'r') as f:
            login_cred = json.loads(f.read())
            client_id = login_cred['client_id']
            client_secret = login_cred['client_secret']
            username = login_cred['username']
            password = login_cred['password']

    else:
        client_id = input(prompt='Please input your client id here:')
        client_secret = getpass.getpass(prompt = 'Please input your client secret here:')
        username = input(prompt='Please input your username here:')

#     password = getpass.getpass(prompt = 'Password: ')

    body_auth = {'grant_type' : 'password',
                'client_id' : client_id,
                'client_secret' : client_secret,
                'username' : username,
                'password' : password,
                'platform' : 'uw-ipynb'}
    res = requests.post(endpoint_auth, data=body_auth)
    auth_json = res.json()
    access_token = auth_json['access_token']
else:
    print('Invalid credential type! Use TEMP, LOCAL, or CLOUD. See the instructions above.')
```

## Create Method
We must create a method that will execute and query the data. 

Note additional documentation on the fields can be found at [Link](https://xbrlus.github.io/xbrl-api/#/fact/getFactDetails) and by clicking `/api/v1/fact/search`.

This is accomplished by using the following code: 

```python
def execute_query(access_token, firm_ciks, years, report_types, get_extensions, xbrl_elements, with_dimensions):

    # below is fields (variable) to be output by XBRL US API.
    # this list can be modified if other/additional information is needed
    # see XBRL US API documentation for a list of all possible fields
    fields = ['entity.cik',
         'entity.name.sort(ASC)',
         'dts.id',
         'fact.id',
         'report.filing-date',
         'period.fiscal-year',
         'period.instant',
         'report.document-type',
         'concept.id',
         'concept.local-name',
         'dimensions.count',
         'dimension.local-name.sort(ASC)',
         'member.local-name',
         'fact.value',
         'unit',
         'fact.decimals',
         'dimension.namespace',
         'member.namespace',
          'fact.has-dimensions'
         ]

    search_endpoint = 'https://api.xbrl.us/api/v1/fact/search'


    params = {
         'period.fiscal-period': 'Y',
         'period.fiscal-year': ','.join(years),
         'unit': 'USD',
         'entity.cik': ','.join(firm_ciks),
         'report.document-type': ','.join(report_types)
         }

    if get_extensions == 'TRUE':
        params['concept.is-base'] = 'FALSE'
    else:
        params['concept.local-name'] =  ','.join(xbrl_elements)

    if with_dimensions == 'ALL':
        dimension_options = ['TRUE', 'FALSE']
    else:
        dimension_options = [with_dimensions]

    all_res_list = []
    for dimensions_param in dimension_options:
        print('Getting the data for: "fact.has-dimensions" = {}'.format(dimensions_param))
        ### Every request will return a max of 2000 results. So we loop until all results are retrieved.
        done_retrieving_all_results = False
        offset = 0
        while not done_retrieving_all_results:
            params['fact.has-dimensions'] = dimensions_param
            params['fields'] = ','.join(fields) + ',fact.offset({})'.format(offset)
            res = requests.get(search_endpoint, params=params, headers={'Authorization' : 'Bearer {}'.format(access_token)})

            ## Interpret as JSON
            res_json = res.json()

            ## Get the results
            ### Retrieve the data list
            res_list = res_json['data']

            ### Add to the results
            all_res_list += res_list

            ## Pagination check
            paging_dict = res_json['paging']
            if paging_dict['count'] >= 2000:
                offset += paging_dict['count']
            else:
                done_retrieving_all_results = True

    ## convert to a DataFrame
    res_df = pd.DataFrame(all_res_list)
    ## remove duplciates; sometimes the same item is reported multiple times throughout the document
    res_df.drop_duplicates(subset = ['entity.name','period.fiscal-year', 'concept.local-name', 'dimension.local-name', 'member.local-name', 'fact.value'], inplace = True)
    ## sort data
    res_df = res_df.sort_values(by=['entity.name','dts.id','concept.local-name','dimension.local-name']).reset_index(drop = True)
    ## reorder table columns
    first_columns = ['entity.name', 'period.fiscal-year', 'report.filing-date', 'concept.local-name', 'fact.value', 'unit','dimension.local-name', 'member.local-name','dimensions.count']
    columns = first_columns + [c for c in res_df.columns if c not in first_columns]
    res_df = res_df[columns]

    print('\nNumber of results that meet the criteria: {}'.format(len(res_df)))

    return res_df
```

## Getting Data
Now we want to extract some data from the firms. This is accomplished by gathering the firm ciks, the years you are interested in, and the report types you want. 

In the following python code we have a list variable named `firm_ciks`, which holds all the ciks you want to extract info on. Then there is the `years` variable which holds all the years you are interested in. The `report_types` variable holds all the report types you want. Also, `columns_to_hide` is used to remove columns that you are not interested in. 

Copy and paste the following code:
```python
firm_ciks =     [
                 '0001018724', ## Amazon (AMZN)
                 '0000354950', ## Home Depot (HD)
                 '0000731766', ## UnitedHealth Group (UNH)
                ]

years = ['2020'] ## Use commas between for multiple years, e.g., '2018','2019','2020'
#years = [str(2013 + i) for i in range(8)] ## Years 2013 to 2020
report_types = ['10-K', '10-K/A']
get_extensions = 'FALSE'
xbrl_elements = [
     'RevenueFromContractWithCustomerExcludingAssessedTax',
     'RevenueFromContractWithCustomerIncludingAssessedTax'
                ]

with_dimensions = 'TRUE'  ## TRUE for require dimensions, FALSE for no dimensions, ALL for all values
res_df = execute_query(access_token, firm_ciks, years, report_types, get_extensions, xbrl_elements, with_dimensions)

#choose which columns to hide
columns_to_hide = ['entity.cik', 'fact.decimals', 'dimension.namespace', 'member.namespace']
columns_to_show = [column for column in res_df.columns if column not in columns_to_hide]

#display the first 40 results
print(res_df[columns_to_show].head(20))
res_df.to_csv("example.csv",index=False)
```