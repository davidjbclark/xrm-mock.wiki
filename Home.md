## Overview

<b>xrm-mock</b> is a fake implementation of the <a href="https://docs.microsoft.com/en-us/dynamics365/customer-engagement/developer/clientapi/reference">Dynamics 365 Client API</a> and Xrm object model.

<b>xrm-mock-generator</b> is an opinionated toolset for building fake Xrm objects.

## Design Goals

Streamline unit testing of client-side scripts for Dynamics 365 by:
* understanding the Xrm object model and generating a fake implementation using default values
* providing control to modify a fake Xrm object to closely match your real implementation in Dynamics