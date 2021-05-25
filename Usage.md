# Usage

## Index

1. [Introduction][intro]
2. [Configuration][config]
3. [Data Entry][entry]
4. [Using Data][using]
5. [Logging Work Hours][working]

## Introduction

CLInvoice can be used to record work which is done by any numbers of `Employee`s in an effort to complete `Jobs` for `Organization`s. When each `Job` is complete, the user may export it in order to send it directly to the client `Organization`.

It is encouraged to read the following sections in order, but it is not necessary. They will bring new users from having no data in the CLInvoice system, to exporting a `Job` for their client.

## Configuration

CLInvoice should be configured before use, so that it has knowledge of which `store`s to use. An overview of the configuration file can be found on the [README][readme], and a comprehensive overview of supported storage adapters can be found later in this section.

To edit the config file, run `clinvoice config`. A default will be generated if none is detected. For more information on this operation, run `clinvoice help config`.

### Adapters

#### Bincode

The bincode adapter is a locally-stored system of files. This is best used for self-employed individuals, rather than `Organization`s.

To configure a `store` named "foo", which uses the bincode adapter, do the following:

```toml
[stores.foo]
adapter = 'Bincode'
path = # path on local computer where files should be stored; e.g. "$HOME/Documents/CLInvoice"
```

Then, one can either set the default `store` to "foo" or use the `-s` option (e.g. `clinvoice -s foo create employee`) to use it. To learn how to set the default `store`, see the [README][readme].

## Data Entry

As stated previously, CLInvoice's purpose is to record information about `Job`s. However, in order to create a `Job` several other pieces of information have to be created first. The following section gives instruction on how to interact with CLInvoice to record information related to `Job`s. To see more information about these operations, run `clinvoice help create`.

### `Location`s

CLInvoice tracks where businesses are physically located in terms of `Location`s. This allows users to query for things such as income by region, `Organization`s by region, and more. Thus, it is unnecessary to create `Location`s for somewhere which an `Organization` will not be. See `clinvoice help create location` for more information about this operation.

It is important to note that `Location`s are stored hierarchically. Therefore, each `Location` in CLInvoice may be located "inside" of another `Location` (e.g. Arizona is located inside the United States). One should keep this hierarchical structure in mind when creating `Location`s, since creating accurately structured data will allow for more apparent exporting and easier querying. However, one should decide how much detail to include in their hierarchy of `Location`s and be consistent with it.

The following example shows how to create [this](https://goo.gl/maps/btyA6LaUuyC9Xehq8) location:

> #### Tip
>
> In this example, the first argument ('North America') is treated as an outermost `Location`. To create a location inside of a `Location` which has already been made (e.g. 'Arizona', after running this snippet) use `clinvoice retrieve location --create-inner`. This command is covered in [another section][using-locations].

```sh
clinvoice create location '2600 West Camelback Road' Phoenix Arizona 'United States' 'North America'
```

Other operations allow for "West Camelback Road" to be searched for, such as to set it as the location of an `Organization`.

### `Organization`s

In the CLInvoice system, `Organization`s serve two purposes:

1. They are clients for `Job`s.
2. They hire `Employee`s (who work on `Job`s for other client `Organization`s).

One `Organization` may serve both purposes (they may act as a client while their `Employee`s work on `Job`s). One `Organization` can even open a `Job`, set themselves as the client, and assign their own `Employee`s to do the work— if required.

To create an operation, one can run `clinvoice create organization`. See `clinvoice help create organization` for more information about this operation.

To create a fictional truck manufacturer named "Acme Hospital", run the following command:

```sh
clinvoice create organization 'Acme Hospital'
```

If reading the sections on this page in order, it is not assumed that you have any knowledge of how to fill this out yet. You may accept the default by closing the editor that popped up. After, select ["2600 West Camelback Road, Phoenix, Arizona, United States, North America"][entry-locations] from the list to assign it as the `Location` of "Acme Hospital".

> #### Note
>
> Queries are covered in the [Query Syntax][queries] wiki page, and a brief tutorial is given in the [Using Data][using] section of this guide.

> #### Tip
>
> The reason to query during `clinvoice create` is to filter large amounts of data. By allowing the you to filter your results, you will be able to much more quickly find what you need.

### `Job`s

Creating a `Job` is done with the `clinvoice create job` command. When first creating a job, only a few pieces of information are solicited. Data such as the work done, notes, and invoice send date are acquired later. See `clinvoice help create job` for more information.

The following command creates a `Job` for the ["Acme Hospital"][entry-organizations]. It keeps track of costs in USD, so that exporting the `Job` will show what is owed of the ["Acme Hospital"][entry-organizations] in their native currency.

> #### Note
>
> The `-c <currency>` option is only required if the currency you want to open the `Job` with is different than the default currency.

```sh
clinvoice create job -c USD 25
```

Upon entering this command, a prompt will appear to query the client `Organization`. The selected `Organization` will be sent the exported `Job` when it is closed.

> #### Note
>
> `Job`s track which `Organization`s have worked on them based on which `Employee`s submit `Timesheet`s.

The second prompt is to enter the objectives which should be completed by the time the `Job` is closed. For example, one may outline steps which need to be taken to create an advertisement, add a feature to preexisting software, or ship goods from a warehouse. To illustrate, this `Job` will create posters for ["Acme Hospital"][entry-organizaitons]'s new MRI machine.

```markdown
> TODO
```

### `Person`s

The previous section showed how to create a `Job`. This `Job`'s client was ["Acme Hospital"][entry-organizations], and the objective of the `Job` was to create posters for the hospital. Before any work can be done on the `Job`, an `Employee` must be created to do the work.

Each `Employee` in the CLInvoice system is represented by an underlying `Person`. The reason that CLInvoice distinguishes between a `Person` and an `Employee` is enable tracking whether some `Employee` of one `Organization` is the same person who is working at another `Organization`. Without an underlying `Person` record to identify the `Employee`, it would not be possible to tell if two `Employee`s simply had the same name or were really the same. This enables us to query the employment history of individuals, as well as track people's current contact information down if they need to be asked any questions about previous work.

> #### Tip
>
> Because there isn't much identifying information for each `Person` in the CLInvoice system, it is recommended that `Organization`s issue each `Employee` their UUID (or otherwise track this information somehow). The information tracked about people through this system is purposefully sparse.

Creating a `Person` is done with `clinvoice create person`. For more information about this operation, see `clinvoice help create person`. For example, a new `Person` named "Reggie Pineda" can be created with the following command:

```sh
clinvoice create person 'Reggie Pineda'
```

### `Employee`s

`Employee`s can be created with the `clinvoice create employee` command. The operation requires at least one `Organization` and `Person` before execution. With each command, prompts will appear to query and select the `Person` which is represented by the `Employee` and the `Organization` where they work. For more information, see `clinvoice help create employee`.

The previous sections on this page have only established [one `Organization`][entry-organizations]. To show how multiple `Organizations` interact on a `Job`, another `Organization` must be created so that this `Employee` can work for them:

```sh
clinvoice create organization 'Unblockable Advertising'
```

The ["2600 West Camelback Road, Phoenix, Arizona, United States, North America"][entry-locations] `Location` will be set to the place of business for this `Organization` as well.

The following command can be used to create a Graphic Designer:

```sh
clinvoice create employee 'Graphic Designer'
```

Four prompts will appear for this command.

1. Which `Organization` is hiring the `Employee`, to which "Unblockable Advertising" can be selected.
2. Which `Person` represented by the `Employee`— ["Reggie Pineda"][entry-persons] can be selected.
3. An interactive prompt to add contact information for the `Employee`. Each piece of contact information has the following properties:
	* A label. This helps to give the information context.
	* A `Location`, `Phone`, or `Email` field.
	* A flag to specify whether the information should be publicly shown on exported `Job`s.
4. Select what the status of the `Employee` is. There are three choices currently (more can be added with a [feature request][issues]):
	* __Employed__, an average `Employee` of the `Organization`.
	* __Not Employed__, someone no longer __Employed__ by the `Organization`.
	* __Representative__, someone who is __Employed__ that represents the `Organization`.

> #### Tip
>
> It is useful to mark ex-`Employee`s as _Not Employed_ rather than deleting their records, so that old `Job`s are still fully viewable and `Timesheet` totals are still accurate.

It can be left up to the reader's interpretation whether the Graphic Designer position entails __representation__ of an `Organization`.

## Using Data

This section covers how data which is already present in the CLInvoice system can be interacted with in various ways. All of these operations are facilitated through the retrieval of data using queries, which is done with the `clinvoice retrieve` command. It is recommended to skim through the [query syntax][queries] documentation before continuing with the rest of the section. Execute `clinvoice help retrieve` to learn more about the different options available to you during retrievals.

> ### Note
>
> By default, `clinvoice retrieve -d`/`--delete` will prevent deleting any information which is being referenced by other information. The `clinvoice retrieve -c`/`--cascade` option disables this.
>
> For example, [this job][entry-jobs] references ["Acme Hostpial"][entry-organizations] and thus `clinvoice retrieve -d organization` would not delete ["Acme Hostpial"][entry-organization]. One must `clinvoice retrieve -d job` [the job][entry-jobs] first. However, you use `clinvoice retrieve -cd organization` on ["Acme Hospital"][entry-organization] it will delete ["Acme Hostpital"][entry-organization], its `Employees`, <u>and</u> any `Job`s for which it is the client.

### `Location`s

This section should be read after the section on [creating `Location`s][entry-locations]. The argument for `clinvoice retrieve location --create-inner` has the same structure as the argument to `clinvoice create location`. For example, execute the following command:

```sh
clinvoice retrieve location --create-inner Milton Ontario Canada
```

Then, using the ["North America"][entry-locations] `Location`, we can enter the following query:

```yaml
---
name:
  condition: EqualTo
  value: "North America"
```

Then, select the `Location` which appears in the prompt. This will create "Milton, Ontario, Canada, North America" as a `Location`.

### `Employee`s

It was mentioned in the [README][readme] that there is a setting (`[employee] default_id`) which should not be set manually. This setting should be set through the following command:

```sh
clinvoice retrieve employee --set-default
```

Executing the above command will prompt the user to query (as would be done with other `clinvoice retrieve` operations) for an `Employee`. If more than one `Employee` is returned by the query, the user will be prompted to select which one should be set to the default. Then, CLInvoice will set that `Employee`'s ID to the `default_id` field. After running this command, one may execute `clinvoice config` to verify that the `[employee] default_id` has been updated.

Additionally, this `Employee` can be retrieved any time with the following command:

```sh
clinvoice retrieve employee --default
```

### `Job`s

A `Job` may be closed for several reasons. One might be so that users cannot add any more `Timesheet`s (covered in [another section][working]), or so that the date which the `Job` was finalized can be shown on the exported `Job` (covered later in this section). To close an open `Job`, execute `clinvoice retrieve job --close`. This will filter out closed `Job`s to make finding what you are working on easier to do. If you want to re-open a `Job` to add more `Timesheet`s, execute `clinvoice retrieve job --reopen` and select that same `Job` again. This will unset the date of closing until the `clinvoice retrieve job --close` operation is executed again.

> #### Note
>
> While one can simply `clinvoice retrieve --update job` to close or re-open a `Job`, these operations are performed so frequently that they have been given their own flags.

To export a `Job` before sending it to a client, you can run `clinvoice retrieve job --export <target>`. This will output a file with the `<target>`'s file extension (typically Markdown and ".md" respectively) with a name as follows:

```ungram
ClientName '--' JobNumber '.' ExportTargetFileExtension
```

For example, if the client's name is "Walmart", the `Job` number is "00000000-0000-0000-0000-000000000000", and the export target is Markdown, the output filename will be "Walmart--00000000-0000-0000-0000-000000000000.md".

## Logging Work Hours

This section discusses how to create `Timesheet`s for `Job`s. [This `Job`][entry-jobs] will be used to demonstrate.

In CLInvoice, `Timesheet`s are used to track what work was done on a `Job`, at what time, and for how long. This is used to generate details reports, and calculate the amount owed when exporting `Job`s. Several things are done automatically by CLInvoice, which alleviate common complaints that users have with other time tracking software:

* The start and end time are automatically set using `clinvoice time start` and `clinvoice time stop`, and rounded to the nearest [interval][readme] from the config.
	* This prevents having to remember what time work was performed during, and round up or down to the client's preference.
	* Some prefer to estimate the time spent on a `Job`, and work in parallel on multiple things at once. This causes the time recorded to not accurately reflect what work has been done.
* CLInvoice prompts the user for what work was done immediately after finishing.
	* This removes any chance of not remembering exactly what was done, which would invalidate most of the use in having detailed reports.
	* Creating a detailed work log increases accountability, and allows others to see what work has already been done on a project.

To begin working on a `Job`, run the following command:

```sh
clinvoice time --default start
```

This will raise a query prompt for the user to search the `Job` that they are working on.

> ### Note
>
> Only open `Job`s accept new work!

If you did not pass the `--default` flag, then a prompt will appear to select which `Employee` is working on the `Job`. This is generally unecessary, unless sharing your computer with another `Employee`.

After this, do any work which is necessary on the `Job`. When you are ready to stop working, run the following command:

```sh
clinvoice time --default stop
```

This command will also prompt the user to query the `Job` they are working on. After selecting the `Job`, a prompt will appear to select which active `Timesheet` to stop. If `--default` is not passed, active `Timesheet`s for all `Employee`s are shown. With `--default`, only `Timesheet`s for the default `Employee` are shown.

After selecting the `Timesheet`, users must enter the work which was done in the time since starting the `Timesheet`. From here, they can optionally enter any `Expense`s which were incurred (e.g. gas for travel, paying a newspaper to place an ad, etc). These `Expenses` will be billed to the client `Organization` when exporting the `Job`.

[config]: https://github.com/Iron-E/clinvoice/wiki/Usage#configuration
[entry-employees]: https://github.com/Iron-E/clinvoice/wiki/Usage#employees
[entry-jobs]: https://github.com/Iron-E/clinvoice/wiki/Usage#jobs
[entry-locations]: https://github.com/Iron-E/clinvoice/wiki/Usage#locations
[entry-organizations]: https://github.com/Iron-E/clinvoice/wiki/Usage#organizations
[entry-persons]: https://github.com/Iron-E/clinvoice/wiki/Usage#persons
[entry]: https://github.com/Iron-E/clinvoice/wiki/Usage#data-entry
[intro]: https://github.com/Iron-E/clinvoice/wiki/Usage#introduction
[issues]: https://github.com/Iron-E/clinvoice/issues
[queries]: https://github.com/Iron-E/clinvoice/wiki/Query-Syntax
[readme]: https://github.com/Iron-E/clinvoice/blob/master/README.md#configuration
[using-employees]: https://github.com/Iron-E/clinvoice/wiki/Usage#employees-1
[using-jobs]: https://github.com/Iron-E/clinvoice/wiki/Usage#jobs-1
[using-locations]: https://github.com/Iron-E/clinvoice/wiki/Usage#locations-1
[using]: https://github.com/Iron-E/clinvoice/wiki/Usage#using-data
[working]: https://github.com/Iron-E/clinvoice/wiki/Usage#logging-work-hours
