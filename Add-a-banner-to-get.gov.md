We sometimes need to put up a banner on get.gov to inform our users about an event. (Because they are different sites, this banner is [different than the one on manage.get.gov](https://github.com/cisagov/manage.get.gov/wiki/Add-a-banner-to-manage.get.gov), though the content is often the same.)

### 1. Decide which type of alert is appropriate.

<img width="836" height="414" alt="image" src="https://github.com/user-attachments/assets/3189ad4a-7bbd-494d-854c-b4181aae8594" />

  * 🟦 **Informative (blue)**: [_includes/banner-info.html](https://github.com/cisagov/get.gov/blob/main/_includes/banner-info.html)
  * 🟨 **Warning (yellow w/exclamation)**: [_includes/banner-warning.html](https://github.com/cisagov/get.gov/blob/main/_includes/banner-warning.html)
  * 🔴 **Error (red)**: [_includes/banner-error.html](https://github.com/cisagov/get.gov/blob/main/_includes/banner-error.html)
  * 🟥 **System outage (maroon w/exclamation)**: [_includes/banner-system-outage.html](https://github.com/cisagov/get.gov/blob/main/_includes/banner-system-outage.html)
  * 🟥 **Service disruption (maroon w/exclamation)**: [_includes/banner-service-disruption.html](https://github.com/cisagov/get.gov/blob/main/_includes/banner-service-disruption.html)
  * 🟥 **Site alert (maroon w/exclamation)**: [_includes/banner-site-alert.html](https://github.com/cisagov/get.gov/blob/main/_includes/banner-site-alert.html)

### 2. After drafting banner text with the team, modify the appropriate file in a branch.

### 3. Call the right banner in [_includes/header.html](https://github.com/cisagov/get.gov/blob/main/_includes/header.html)
  * See the comment at https://github.com/cisagov/get.gov/blob/main/_includes/header.html#L8-L14 for name and placement.

### 4. Make a PR
  * A PR where we've added a banner can be seen at https://github.com/cisagov/get.gov/commit/687ce21521be22859c4e69a0e572d57e9da389bc. 