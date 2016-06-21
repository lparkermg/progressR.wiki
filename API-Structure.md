This document shows the basic API structure used with ProgressR.

#Valid API Calls:

###Base - /ProgressR/

This is the base part of the URL used to access the ProgressR API.

##Sections:

These are the API's related to the sections

###POST - /section/

Sets up a new section ready to have graphs added to it.

_Sent Data:_

```
{
    "Title":"Something",
    "Description":"Something Else",
    "Graphs":null
}
```

_Returned Data:_

`Nothing - Status Code: 201`

###GET - /section/all/

Gets all the sections that are available.

_Sent Data:_

`Nothing`

_Returned Data:_

```
{[
    {"Id":"36883a58-4a1b-40ea-b90a-81af859528b1",
        "Title":"Money Goals",
        "Description":"Goals that directly involve money.",
        "Graphs":[
            {"Id":"Guid Here",
                "Title":"Car Loan 1 Progress",
                "Description":"Progress on my first car loan.",
                "TargetAmount":"2000.00",
                "CurrentAmount":"1234.56"}
        ]
    },
    {"Id":"32174065-1cb7-4e10-af9f-9cc18d9cbfb4",
        "Title":"Fitness Goals",
        "Description":"Goals that directly involve money.",
        "Graphs":[
                 {"Id":"Guid Here",
                "Title":"Weight Progress",
                "Description":"Progress on losing weight.",
                "TargetAmount":"110.00",
                "CurrentAmount":"128.00"}
       ]
    },
    {"Id":"2f78ecc0-0275-40ba-b77f-e9b770a19386",
        "Title":"Other Goals",
        "Description":"Other Goals.",
        "Graphs":[]
    }
]}

Status Code: 200
```

###GET - /section/{id}

This will get a single section based on the ID in the Parameter.

_Parameters:_

`{id} = Section Id.`

_Sent Data:_

`Nothing`

_Returned Data:_

```
{"Id":"32174065-1cb7-4e10-af9f-9cc18d9cbfb4",
    "Title":"Fitness Goals",
    "Description":"Goals that directly involve money.",
    "Graphs":[
             {"Id":"Guid Here",
            "Title":"Weight Progress",
            "Description":"Progress on losing weight.",
            "TargetAmount":"110.00",
            "CurrentAmount":"128.00"}
   ]
}
```
###DELETE - /section/{id}

Deletes the section associated with the {id} tag.
_Parameters:_

`{id} = Section Id.`

_Sent Data:_

`Nothing`

_Returned Data:_

`Nothing - Status Code: 200`

##Graphs:

These are the API calls that relate to the graphs.

###POST - /section/{id}/graph/

This will add as new graph to the section corresponding to the set id.

_Parameters:_

`{id} = Section Id.`

_Sent Data:_

```
{
    "Title":"Credit Card",
    "Description":"Progress on Paying off Credit Card",
    "TargetAmount":"1000.00",
    "CurrentAmount":"512.00"
}
```

_Returned Data:_

`Nothing - Status Code: 201`

###PUT - /section/{id-s}/graph/{id-g}/

This will update the selected graph with new data.

_Parameters:_

```
{id-s} = Section Id.
{id-g} = Graph Id.
```

_Sent Data:_

```
{
    "Title":"Credit Card",
    "Description":"Progress on Paying off Credit Card",
    "TargetAmount":"1000.00",
    "CurrentAmount":"785.00"
}
```

_Returned Data:_

`Nothing - Status Code: 200`

###GET - /section/{id-s}/graph/{id-g}/

Gets a single graph based on the parameters provided.

_Parameters:_

```
{id-s} = Section Id.
{id-g} = Graph Id.
```

_Sent Data:_

`Nothing`

_Returned Data:_

```
{
    "Id":"0a2ed201-1834-4355-ab01-5c74c560be24",
    "Title":"Something",
    "Description":"Something",
    "TargetAmount":"1.00",
    "CurrentAmount":"0.50"
}

Status Code: 200
```