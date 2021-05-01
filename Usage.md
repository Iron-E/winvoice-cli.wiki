# Usage

## Index

1. [Introduction](https://github.com/Iron-E/clinvoice/wiki/Usage#introduction)
2. [Configuration](https://github.com/Iron-E/clinvoice/wiki/Usage#configuration)
3. [Data Entry](https://github.com/Iron-E/clinvoice/wiki/Usage#data-entry)
4. [Using Data](https://github.com/Iron-E/clinvoice/wiki/Usage#using-data)
5. [Logging Work Hours](https://github.com/Iron-E/clinvoice/wiki/Usage#logging-work-hours)

## Introduction

CLInvoice can be used to record work which is done by any numbers of `Employee`s in an effort to complete `Jobs` for `Organization`s. When each `Job` is complete, the user may export it in order to send it directly to the client `Organization`.

Below is a step-by-step guide to show how one can go from having no data in the CLInvoice system, to exporting a `Job` for a client.

## Configuration

The first step to using CLInvoice is to configure it. Before any data can be entered or retrieved, one must edit their configuration file so that CLInvoice knows where to load and save things. An overview of the configuration file can be found on the [README](https://github.com/Iron-E/clinvoice/blob/master/README.md#configuration), and a comprehensive overview of supported storage adapters can be found later in this section.

To edit the config file, run `clinvoice config`. For more information on this operation, run `clinvoice help config`.

### Adapters

#### Bincode

The bincode adapter is a locally-stored system of files. This is best used for self-employed individuals, rather than `Organization`s.

To configure a `store` named "foo", which uses the bincode adapter, do the following:

```toml
[stores.foo]
adapter = 'Bincode'
path = # path on local computer where files should be stored; e.g. "$HOME/Documents/CLInvoice"
```

Then, one can either set the default `store` to "foo" or use the `-s` option (e.g. `clinvoice -s foo create employee`) to use it.

## Data Entry

The second step to using CLInvoice is to enter data which will be tracked by the program. There are a number of commands which help you do this— for an overview run `clinvoice help create`.

### `Location`s

CLInvoice tracks where businesses are physically located in terms of `Location`s. This allows users to query for things such as income by region, `Organization`s by region, and more. Thus, it is unnecessary to create `Location`s for somewhere which an `Organization` will not be. See `clinvoice help create location` for more information about this operation.

It is important to note that `Location`s are stored hierarchically. Therefore, each `Location` in CLInvoice may be located "inside" of another `Location` (e.g. Arizona is located inside the United States). One should keep this hierarchical structure in mind when creating `Location`s, since creating accurately structured data will allow for more apparent exporting and easier querying. However, one should decide how much detail to include in their hierarchy of `Location`s and be consistent with it.

The following example shows how to create [this](https://goo.gl/maps/btyA6LaUuyC9Xehq8) location:

> #### Note
>
> In this example, the first argument ('North America') is treated as an outermost `Location`. To create a location inside of a `Location` which has already been made (e.g. 'Arizona', after running this snippet) use `clinvoice retrieve location --create-inner`. This command is covered injdepth in [another section](https://github.com/Iron-E/clinvoice/wiki/Usage#locations-1).

```sh
clinvoice create location 'North America' 'United States' Arizona Phoenix '2600 West Camelback Road'
```

Later on, we can search for "West Camelback Road" to set it as the `Location` for an `Organization`.

### `Organization`s

TODO `clinvoice create organization`

### `Person`s

Before we can create an `Employee` for our new `Organization`, we must create a `Person` to represent it. The reason that CLInvoice distinguishes between a `Person` and an `Employee` is that we wish to be able to track whether some `Employee` of one `Organization` is the same person who is working at another `Organization`. Without an underlying `Person` record to identify the `Employee`, it would not be possible to tell if two `Employee`s simply had the same name or were really the same.

This enables us to query the employment history of individuals, as well as track people's current contact information down if they need to be asked any questions about previous work.

> #### Note
>
> Because there is not identifying information for each `Person` in the CLInvoice system, it is recommended that `Organization`s issue each `Employee` their UUID (or otherwise track this information somehow). The information tracked about people through this system is purposefully sparse.

We can create `Person`s with `clinvoice create person`. For more information about this operation, see `clinvoice help create person`.

==TODO: write guide==

### `Employee`s

Now that we have created an `Organization` and a `Person`, we can create an `Employee` which references them. This is done with the `clinvoice create employee` command. For more information, see `clinvoice help create employee`.

==TODO: write guide==

### `Job`s

Before creating a `Job`, you should go back and create one more `Organization` to be our client in this example. After doing so, we may create a `Job`. This is done with the `clinvoice create job` command. See `clinvoice help create job` for more information.

==TODO: write guide==

## Using Data

Before, we were entering data into the CLInvoice system. Now we must understand how to find what was entered (or else, why enter it at all?).

### `Location`s

==TODO:== `clinvoice retrieve location`

### `Organization`s

==TODO:== `clinvoice retrieve organization`

### `Person`s

==TODO:== `clinvoice retrieve person`

### `Employee`s

==TODO:== `clinvoice retrieve employee`

### `Job`s

==TODO:== `clinvoice retrieve job`

## Logging Work Hours

Now that we have an example `Job` open, we must log some work on it.

==TODO:== `clinvoice time`
