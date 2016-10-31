### Add Page
When a page changes or a new tab is created make a post request to '/newpage/' with the following JSON:

    {"tab":[integer tab id], "title":"[page title]", "domain":"[domain title]", "url":"[full url]"}

### Close Tab
When a tab is closed, make a post request to '/closetab/' with the following JSON:

    {"tab":[integer tab id]}

### Active Changed
When active tab changes, make a post request to '/active/' with the following JSON:

    {"tab":[integer tab id]}

### Get Tabs by Day
When you want to get all tabs/domains for a given day, make a post request to '/tabinfo/' with the following JSON:

    {"month": 10, "day":30, "year":2016}

### Add Category To Page
When you want to add a category to a page make a post request to '/addcategorypage/' with the following JSON:

    {"url":"[full url]", "category":"[category title]"}

### Delete Category From Page
When you want to delete a category from a page, make a post request to '/deletecategorypage/' with the following JSON:

    {"url":"[full url]", "category":"[category title]"}

### Change Star/Unstar
When you want to update the star attribute on a page, make a post request to '/updatestar/' with the following JSON:

    {"url":"[full url]", "star":[true/false]}

### Add Category
When you want to add a category, make a post request to '/addcategory/' with the following JSON:

    {"category":"[category title]"}

### Delete Category
When you want to delete a category, make a post request to '/deletecategory/' with the following JSON:

    {"category":"[category title]"}