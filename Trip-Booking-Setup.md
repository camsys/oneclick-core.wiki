# Introduction

OneClickCore supports trip booking via external booking services. Below is a guide for configuring these services in OneClickCore.


# RidePilot

1. Enter RidePilot server URL and API Token in the Admin/Configs page, under the External Trip Booking Services section.

    _Note:_ Be sure to include the URL through though the API version. e.g., ```https://ridepilot2-qa.camsys-apps.com/api/v1```

2. Set up one or more services to book via RidePilot. Do this by editing the service via the Admin/Services page. Scroll to the bottom of the Edit Service page and select "RidePilot" from the Booking API dropdown in the Booking section. Enter the service's provider_id as it appears in RidePilot.
3. To book a trip, users must enter a customer_id and token via the UI when booking the trip.


# Ecolane

_NOT YET SUPPORTED_


# Trapeze

_NOT YET SUPPORTED_