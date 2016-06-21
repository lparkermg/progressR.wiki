This document shows the basic API structure used with ProgressR.

##Valid API Calls:

###Sections:

**Base - /ProgressR/**

This is the base part of the URL used to access the ProgressR API.

**POST - /section/**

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

`Nothing`

**GET - /section/all/**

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
```

###Graphs: