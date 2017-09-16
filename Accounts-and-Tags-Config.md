This is the old smokenetwork config using accounts and tags

```

# ---------------------------------------------------------------------------
# smokenetwork
# ---------------------------------------------------------------------------

python3 reindex.py '{
  "_id": "sn-announcements",
  "name": "Official Announcements",
  "group": "sn",
  "group_order": 1,
  "forum_order": 1,
  "description": "Announcements from the official SmokeNetwork team",
  "tags": [],
  "accounts": ["smokenetwork"]
}'

python3 reindex.py '{
  "_id": "sn-general",
  "name": "General Discussion",
  "group": "sn",
  "group_order": 1,
  "forum_order": 2,
  "description": "General discussions about Cannabis",
  "tags": ["cannabis"]
}'

python3 reindex.py '{
  "_id": "sn-smokenetwork",
  "name": "Smoke Network Lounge",
  "group": "sn",
  "group_order": 1,
  "forum_order": 3,
  "description": "Smoke Network Lounge",
  "tags": ["smokenetwork"]
}'

python3 reindex.py '{
  "_id": "sn-tools",
  "name": "Toking Tools",
  "group": "sn",
  "group_order": 1,
  "forum_order": 4,
  "description": "Toking Tools",
  "tags": ["weedtools", "dabtools", "bongs", "bubblers", "pipes", "vapes" ]
}'

python3 reindex.py '{
  "_id": "sn-medical",
  "name": "Medical Marijuana",
  "group": "sn",
  "group_order": 1,
  "forum_order": 5,
  "description": "Medical Marijuana",
  "tags": ["medicalmarijuana", "medicalcannabis"]
}'

python3 reindex.py '{
  "_id": "sn-news",
  "name": "News",
  "group": "sn",
  "group_order": 1,
  "forum_order": 6,
  "description": "News",
  "tags": ["cannabisnews", "marijuananews"]
}'

python3 reindex.py '{
  "_id": "sn-legalize",
  "name": "Legalization and Activism",
  "group": "sn",
  "group_order": 1,
  "forum_order": 7,
  "description": "Legalization and Activism",
  "tags": ["legalizecannabis"]
}'

python3 reindex.py '{
  "_id": "sn-grow",
  "name": "Growers Corner",
  "group": "sn",
  "group_order": 1,
  "forum_order": 8,
  "description": "Growers Corner",
  "tags": ["cannabisgrowing", "marijuanagrow"]
}'

python3 reindex.py '{
  "_id": "sn-support",
  "name": "Support",
  "group": "sn",
  "group_order": 1,
  "forum_order": 9,
  "description": "Support",
  "tags": ["smokenetwork-support"]
}'


```
