# Setting up your XBRL account
Sign up for your account at [Signup Link](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fxbrl.us%2Fregister&data=05%7C01%7Cspsander%40g-mail.buffalo.edu%7C12207c2a7de04e76a4a808db8d31dcc2%7C96464a8af8ed40b199e25f6b50a20250%7C0%7C0%7C638259017512271064%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=Czm%2BzS2P7x%2Fgp%2FcIgWgLG6Z3TiRyBQqQ6LDbPn5RrPI%3D&reserved=0)

# Getting Started
To use the XBRL API, you will need to create a credential by going to [Link](https://xbrl.us/home/use/xbrl-api/access-token/) and clicking on `Create Client`.

Note the `Client ID` and `Client Secret`.

# Gathering XBRL Data
To interact with XBRL, you will need to use Python. 

I suggest using Google Colab. 

Google Colab is a notebook environment that will allow you to use Python immediately without any setup required. However, you will need to use a Gmail account.

## Required Python Libraries
You will need to import the following libraries in order to follow this tutorial:
* os, re, sys (to work with operating system and text)
* json (to read a popular data representation format, JSON)
* requests (to handle HTTP (web) requests)
* pandas as pd (for tabular manipulation and computation)
* numpy as np (for numerical computations)
* getpass (to interactively request password input for a user)

To import the libraries above copy the following code into your Google Colab cell:
```python
import os, re, sys # to work with operating system and text
import json # to read a popular data representation format, JSON
import requests # to handle HTTP (web) requests
import pandas as pd # for tabular manipulation and computation
import numpy as np # for numerical computations
import getpass # to (interactively) request password input for a user
```
