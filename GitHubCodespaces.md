References to MS Learn Code with GitHub Codespaces course made as of Nov 14th, 2026

# What is GitHub Codespaces?

It is a cloud-hosted environment that can be opened directly within GitHub repositories (green Code button when on repo home page) to develop code, either within the browser or connected to a local install of VS Code.

# Pros

* Tied directly into GitHub repos, which are commonly used with astro software packages

* Easy to have code public, integrated into the workflow

* Easy for others to access and use code since environment can be customized for any Codespace opened for the repo, dependencies set once for everyone without having to manage virtual environment locally

* Don't need a device with certain specs or above, good for doing research without funding and for following open science principles to make easy to use for others

* Saves uncommitted changes until the Codespace is deleted (not just closed from the browser window or local install or even when its stopped, which happens 30 min after closing or when you intentionally stop it), so robust against device disconnecting from internet or shutting off

* "You can disconnect and reconnect to an active Codespace without affecting its running processes" (MS Learn Code with GitHub Codespaces, Unit 2) > don't have to babysit running code at least for some period of time

# Good to know

* Inactive Codespaces delete after 30 days, so uncommitted changes are retained for that period of time if the Codespace is not intentionally deleted before then

* Post-change scripts are for any customizations want to make to the Codespace that isn't covered by features or extensions

* Codespace runs on Linux, can't run the container on Windows or macOS

* Free personal accounts have 15 GB/month of storage and 120 core hrs/month of compute time (more cores -> less runtime, 60 hrs/month on 2-core or 30 hrs/month on 4-core option). Usage will be blocked once that is hit when no payment method on file. Stop any Codespaces once done using them to avoid the 30 min idle timeout contributing to the limit.

* You can only see Codespaces you create. You can create Codespaces for yourself on repos you own or that others own

# Questions

* What happens if you have data not hosted in the repository you want to run code on? Will Codespaces be suitable for that? Where should input/output data go?

* How will managing specific versions of Python packages work?

* Any reason to put files outside workspaces dir? Or should always keep them within?

* NASA Open Science 101 course mentioned Binder as an option to help make code easily accessible and testable for others, does Codespaces fill that same function?