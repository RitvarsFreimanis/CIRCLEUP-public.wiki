# Using a SmartBin in the app

[Home](Home) · [Device setup and operation](SmartBin-Operation)

SmartBins measure household waste weight and send readings to the cloud. The app
shows charts for registered household devices. This page covers the app workflow;
use the matching hardware/firmware manual for calibration and physical setup.

## Connect the household device

1. Confirm that your account belongs to the intended household.
2. Open **Manage SmartBins** / the SmartBin section in your profile.
3. Use the add action and provide the device identifier, name and available
   category/waste-type fields. Use QR scanning where offered and allow camera
   access only if you choose to scan.
4. Check the identifier against the device label and save.
5. After the device is configured and reporting, open its chart.

Registration in the app does not set up the device's home Wi-Fi, calibration or
cloud certificate. The physical unit needs those steps separately. If a device is
already registered elsewhere, ask the project team to resolve the assignment.

## Read the charts

Select the offered daily, weekly, monthly or all-time grouping. These options
summarize changes in measured weight over different periods. New readings can take
time to arrive, and an open app view may need a refresh/refetch.

The current chart calculation adds positive changes between samples and ignores
weight decreases from emptying. It therefore estimates observed additions, rather
than simply showing current contents. The beginning of a selected window and
sampling gaps can affect totals; see [the integration details](SmartBin-Cloud-Integration)
for limitations.

A category is assigned to a bin; the scale does not identify what material was
put into it. Weight also does not automatically become avoided CO₂ or an LCA
answer. Record activity savings in the relevant task/habit report.

## Manage or remove

Read the menu and confirmation text carefully. Removing the bin's registry record
and deleting its measurement history are separate choices. Data cleanup can run
asynchronously. Ask the project team before deleting readings used for research.

If no readings appear, check power, Wi-Fi, calibration/start state, household and
device ID. The [operation guide](SmartBin-Operation) includes troubleshooting.
Avoid recalibrating or clearing data just to refresh an app chart.

## Optional demonstration screen

The source includes a SmartBin demonstration/game screen. It uses configured
weight ranges to select predefined educational cards. This is distinct from
real-world automatic product recognition and from the participant's LCA records;
its availability depends on the deployment and demonstration setup.
