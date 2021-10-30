# Usage

## Index

1. [Quick Links][quick-links]
2. [Introduction][intro]
3. [Setup][setup]
4. [Creating Data][create]
5. [Deleting Data][delete]
6. [Retrieving Data][retrieve]
7. [Updating Data][update]

## Quick Links

* [Configuration options][doc-config]
* [Duration syntax][doc-humantime-duration]
* [Export formats][doc-export-format]
* Search condition syntax:
	* [Contact][doc-match-contact]
	* [Employee][doc-match-employee]
	* [Expense][doc-match-expense]
	* [Job][doc-match-job]
	* [Location][doc-match-location]
	* [Organization][doc-match-organization]
	* [Timesheet][doc-match-timesheet]
* Terminology:
	* [Contact][doc-schema-contact]
	* [Employee][doc-schema-employee]
	* [Expense][doc-schema-expense]
	* [Job][doc-schema-job]
	* [Location][doc-schema-location]
	* [Organization][doc-schema-organization]
	* [Timesheet][doc-schema-timesheet]
* [Supported currencies][doc-money-currencies]

## Introduction

CLInvoice's purpose is to store, manipulate, and search for information about work (i.e. timesheets) which is done on jobs at the behest of a client organization. At the completion of a job, an invoice may be exported which automatically calculates the amount owed by the client; this is based on any expenses, and the amount of time spent working (given an hourly rate).

Following along in order should

## Setup

Before using CLInvoice:

1. It should be configured— see the [documentation][doc-config].
2. All `[stores]` should be initialized; run `clinvoice help init` for more information.

Before exporting jobs with CLInvoice:

1. Make sure the `[organizations] employer_id` configuration setting is set— see `clinvoice help retrieve organization`.

## Creating Data

The following section gives instruction on how to use CLInvoice to store new information.

> ### Note
>
> All text entered into CLInvoice is case-sensitive; if you type "jImBo", it _will_ be recorded as such.

> ### Note
>
> The `clinvoice create job --objectives`, `clinvoice create job --notes`, `clinvoice create timesheet --work-notes` should all use consistent syntax for a supported [export format][doc-export-foramt].

See `clinvoice help create` for more information.

### Contacts

This command:

* adds a new address (the "Headquarters") to the contact information, and
* prompts you to search for the address of the "Headquarters" using a [condition][doc-match-location].
	* __Note:__ to skip the prompt, `--address path/to/file.yaml` will read the condition from the path specified.

```sh
clinvoice create contact --address --label 'Headquarters'
```

This command adds a new email address (the "Primary Email") to the contact information:

```sh
clinvoice create contact --email 'my_email@webserver.com' --label 'Primary Email'
```

This command adds a new phone number (the "Front Desk") to the contact information:

```sh
clinvoice create contact --phone '18005555555' --label 'Front Desk'
```

This command adds anything else to the contact information:

```sh
clinvoice create contact '@my_username' --label 'PayPal'
```

See `clinvoice help create contact` for more information.

### Employees

This command creates an employed employee, "Jerry Seinfeld", who is a comedian:

```sh
clinvoice create employee --name 'Jerry Seinfeld' --status Employed --title Comedian
```

See `clinvoice help create employee` for more information.

### Locations

This command creates "Phoenix, Arizona":

```sh
clinvoice create location Phoenix Arizona
```

> #### Note
>
> The following commands will prompt you to search for an existing location using a [condition][doc-match-location].

This command:

* creates "USA", and
* prompts you to search for locations which "USA" is outside of (e.g. "Arizona" → "Arizona, USA") using a [condition][doc-match-location].
	* __Note:__ to skip the prompt, `--outside path/to/file.yaml` will read the condition from the file specified.

```sh
clinvoice create location USA --outside
```

This command:

* creates "Desert View", and
* prompts you to search for the location which "Desert View" is inside of (e.g. "Desert View" → "Desert View, Phoenix, Arizona, USA") using a [condition][doc-match-location].
	* __Note:__ to skip the prompt, `--inside path/to/file.yaml` will read the condition from the file specified.

```sh
clinvoice create location 'Desert View' --inside
```

This command:

* creates "Arizona",
* prompts you to search for the location which "Arizona" is inside of (e.g. "Arizona" → "Arizona, USA") using a [condition][doc-match-location], and
	* __Note:__ to skip the prompt, `--inside path/to/file.yaml` will read the condition from the file specified.
* prompts you to search for the locations which "Arizona" is outside of (e.g. "Phoenix" → "Phoenix, Arizona") using a [condition][doc-match-location].
	* __Note:__ to skip the prompt, `--outside path/to/file.yaml` will read the condition from the file specified.

```sh
clinvoice create location Arizona --inside --outside
```

See `clinvoice help create location` for more information.

### Organizations

This command:

* creates an organization named "My Company"; and
* prompts you to search for its location using a [condition][doc-match-location]:

```sh
clinvoice create organization --name 'My Company'
```

This command:

* creates an organization named "My Company"; and
* reads the [condition][doc-match-location] for its location from the file specified.

```sh
clinvoice create organization --location path/to/file.yaml --name 'My Company'
```

See `clinvoice help create organization` for more information.

### Jobs

This command:

* creates a new job with an hourly rate of 20.00 USD (see the list of [supported currencies][doc-money-currencies]), and objectives;
* counts work towards the hourly rate in increments of time from the `[jobs] default_increment` setting.
* prompts you to search for the client organization using a [condition][doc-match-organization];
* set its open date to "now"; and

```sh
clinvoice create job \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the previous, but uses the `[organizations] employer_id` field of your configuration file instead of a match condition:

```sh
clinvoice create job \
  --employer \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the first, but uses the [condition][doc-match-organization] in the file provided:

```sh
clinvoice create job \
  --client path/to/file.yaml \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the first, but sets the open date of the job to 1:00:00PM on the 3rd of January, 2022:

```sh
clinvoice create job \
  --date-open '2022-01-03T13:00:00' \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the previous, but sets the close date of the job to 1:00:00PM on the 4th of January, 2022:

```sh
clinvoice create job \
  --date-open '2022-01-03T13:00:00' \
  --date-close '2022-01-04T13:00:00' \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the previous, but sets the issue date of the invoice to 1:00:00PM on the 5th of January, 2022:

```sh
clinvoice create job \
  --date-open '2022-01-03T13:00:00' \
  --date-close '2022-01-04T13:00:00' \
  --date-invoice-issued '2022-01-05T13:00:00' \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the previous, but sets the paid date of the invoice to 1:00:00PM on the 6th of January, 2022:

```sh
clinvoice create job \
  --date-open '2022-01-03T13:00:00' \
  --date-close '2022-01-04T13:00:00' \
  --date-invoice-issued '2022-01-05T13:00:00' \
  --date-invoice-paid '2022-01-06T13:00:00' \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the first, but work is counted towards the hourly rate in the specified increments of [time][doc-humantime-duration]:

```sh
clinvoice create job \
  --increment '15min' \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

This command is the same as the first, except that it adds an additional note:

```sh
clinvoice create job \
  --notes 'Must be completed by 2023' \
  --hourly-rate '20.00 USD' \
  --objectives 'Do something for the client'
```

See `clinvoice help create job` for more information.

### Timesheets

This command:

* creates a new timesheet where work began "now";
* prompts you to serach for the employee doing the work with a [condition][doc-match-employee]; and
* prompts you to search for the job which the work is being done for with a [condition][doc-match-job].

```sh
clinvoice create timesheet
```

This command:

* creates a new timesheet, which has a beginning time set to "now", no end time (i.e. the work being done is in progress);
* prompts you to search for the job which the work is being done for with a [condition][doc-match-job]; and
* sets the employee doing the work to the one from the `[employees] id` setting.

```sh
clinvoice create timesheet --default-employee
```

This command:

* creates a new timesheet, which has a beginning time set to "now", no end time (i.e. the work being done is in progress);
* prompts you to search for the job which the work is being done for with a [condition][doc-match-job]; and
* reads the [condition][doc-match-employee] for the employee doing the work from the file specified.

```sh
clinvoice create timesheet --employee path/to/file.yaml
```

This command:

* creates a new timesheet, which has a beginning time set to "now", no end time (i.e. the work being done is in progress);
* prompts you to search for the employee which is doing the work with a [condition][doc-match-employee]; and
* reads the [condition][doc-match-job] for the job which the work is being done for from the file specified.

```sh
clinvoice create timesheet --job path/to/file.yaml
```

This command is the same as the first, but sets the time that work began to 1:00:00PM on the 3rd of January, 2022:

```sh
clinvoice create timesheet --time-begin '2022-01-03T13:00:00'
```

This command is the same as the previous, but sets the end time to 1:00:00PM on the 3rd of January, 2022:

```sh
clinvoice create timesheet --time-begin '2022-01-03T13:00:00' --time-end '2022-01-04T13:00:00'
```

This command is the same as the first, but adds notes about the work which has been done:

```sh
clinvoice create timesheet --work-notes '* Delivered the item to the client'
```

See `clinvoice help create timesheet` for more information.

### Expenses

This command creates a travel expense

This command:

* creates a travel expense, and
* prompts you to search with a [condition][docs-match-timesheet].

```sh
clinvoice create expense \
  --category 'Office Supplies' \
  --cost '20.00 USD' \
  --description 'Restocked office staplers'
```

This command is the same as the previous, but reads the [condition][doc-match-timesheet] for the timesheet this expense is related to from the filepath provided:

```sh
clinvoice create expense \
  --category 'Office Supplies' \
  --cost '20.00 USD' \
  --description 'Restocked office staplers' \
  --timesheet path/to/file.yaml
```

## Deleting Data

The following section gives instruction on how to use CLInvoice to remove existing information.

> ### Note
>
> By default, `clinvoice delete` will prompt you to enter a [condition][quick-links].
>
> To reuse one you have already written, save it to a file and run `clinvoice delete -m path/to/file.yaml` as your base command (e.g. `clinvoice delete -m path/to/file.yaml location`).

> ### Note
>
> `clinvoice delete` will prevent deleting any information which is being referenced by other information.
>
> For example, [this job][create-jobs] references ["Acme Hostpial"][create-organizations] and thus `clinvoice delete organization` would not delete ["Acme Hostpial"][create-organization]. One must `clinvoice delete job` [the job][create-jobs] first.

See `clinvoice help delete` for more information.

## Retrieving Data

The following section gives instruction on how to use CLInvoice to retrieve existing information.

> ### Note
>
> By default, `clinvoice retrieve` will prompt you to enter a [condition][quick-links].
>
> To reuse one you have already written, save it to a file and run `clinvoice retrieve -m path/to/file.yaml` as your base command (e.g. `clinvoice retrieve -m path/to/file.yaml location`).

See `clinvoice help retrieve` for more information. Below are the `clinvoice retrieve` operations which have special options, and examples of their use.

### Employees

This command (ignoring `clinvoice retrieve -m`)  retrieves the employee specified by the `[employees] id` setting:

```sh
clinvoice retrieve employee --default
```

This command prompts you to search for an employee using a [condition][doc-match-employee], and sets the `[employees] id` setting with it:

```sh
clinvoice retrieve employee --set-default
```

See `clinvoice help retrieve employee` for more information.

### Jobs

This command prompts you to search for jobs using a [condition][doc-match-job], then exports the selected jobs to the format specified:

```sh
clinvoice retrieve job --export markdown
```

This command is the same as the previous, but reports all financial records in the given currency:

```sh
clinvoice retrieve job --export markdown --currency USD
```

This command is the same as the first, but outputs all the exported jobs in the directory specified:

```sh
clinvoice retrieve job --export markdown --output-dir ./invoices
```

See `clinvoice help retrieve job` for more information.

### Organizations

This command (ignoring `clinvoice retrieve -m`)  retrieves the organization specified by the `[organizations] employer_id` setting:

```sh
clinvoice retrieve organization --employer
```

This command prompts you to search for an organization using a [condition][doc-match-organization], and sets the `[organizations] employer_id` setting with it:

```sh
clinvoice retrieve organization --set-employer
```

See `clinvoice help retrieve organization` for more information.

## Updating Data

The following section gives instruction on how to use CLInvoice to change existing information.

> ### Note
>
> By default, `clinvoice update` will prompt you to enter a [condition][quick-links].
>
> To reuse one you have already written, save it to a file and run `clinvoice update -m path/to/file.yaml` as your base command (e.g. `clinvoice update -m path/to/file.yaml location`).

A given record might be presented for editing like so:

```yaml
# Make any desired edits to the Employee

---
name: My Name
status: Employed
title: CEO
```

You can change any of the values presented (e.g. "My Name", "Employed", "Janitor"), but not the labels they have (e.g. "name", "status", "title"). Here is a new example, which makes valid changes to the previous:

```yaml
---
name: Another Name
status: Fired
title: CEO
```

See `clinvoice help update` for more information. Below are the `clinvoice update` operations which have special options, and examples of their use.

### Employees

This command prompts you to update the employee specified by the `[employees] id` setting.

```sh
clinvoice update employee --default
```

### Jobs

This command prompts you to search for jobs with a [condition][doc-match-job], then sets their date of completion to the current day.

```sh
clinvoice update job --close
```

This command prompts you to search for jobs with a [condition][doc-match-job], then unsets their date of completion.

```sh
clinvoice update job --reopen
```

This command prompts you to search for jobs with a [condition][doc-match-job], then sets the date that invoices were sent to their respective clients to today:

```sh
clinvoice update job --invoice-issued
```

This command prompts you to search for jobs with a [condition][doc-match-job], then sets the date that invoices were paid by their respective clients to today:

```sh
clinvoice update job --invoice-paid
```

### Organizations

This command prompts you to update the employee specified by the `[organizations] employer_id` setting.

```sh
clinvoice update organization --employer
```

### Timesheets

This command prompts you to search for timesheets with a [condition][doc-match-timesheet], then sets the time that the work session concluded to now:

```sh
clinvoice update timesheet --stop
```

This command prompts you to search for timesheets with a [condition][doc-match-timesheet], then unsets the time that the work session concluded:

```sh
clinvoice update timesheet --restart
```

[create]: #Creating-Data
[doc-config]: https://docs.rs/clinvoice-config/latest/clinvoice_config/struct.Config.html
[doc-export-format]: https://docs.rs/clinvoice-export/latest/clinvoice_export/enum.Format.html
[doc-humantime-duration]: https://docs.rs/humantime/latest/humantime/fn.parse_duration.html
[doc-match-contact]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchContact.html#YAML
[doc-match-employee]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchEmployee.html#YAML
[doc-match-expense]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchExpense.html#YAML
[doc-match-job]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchJob.html#YAML
[doc-match-location]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchLocation.html#YAML
[doc-match-organization]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchOrganization.html#YAML
[doc-match-timesheet]: https://docs.rs/clinvoice-match/latest/clinvoice_match/struct.MatchTimesheet.html#YAML
[doc-money-currencies]: https://docs.rs/money2/latest/money2/enum.Currencies.html
[doc-schema-employee]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Employee.html
[doc-schema-expense]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Expense.html
[doc-schema-job]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Job.html
[doc-schema-location]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Location.html
[doc-schema-organization]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Organization.html
[doc-schema-timesheet]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Timesheet.html
[doc-terms-contact]: https://docs.rs/clinvoice-schema/latest/clinvoice_schema/struct.Contact.html
[intro]: #Introduction
[quick-links]: #Quick-Links
[retrieve]: #Retrieving-Data
[setup]: #Setup
[update]: #Updating-Data
