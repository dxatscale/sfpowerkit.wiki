```
{
  "pool": {
        "expiry": 1, // Number, Required, Days which the scratch org  need to be expired 
        "tag":"core", //String,Required,flag to create the pool with a grouping tag
        "max_allocation": 10, // Number, Required, Number of scratch orgs to be allocated, This field will be ignored if pool users are utilized
        "config_file_path": "config/project-scratch-def.json", // String, Required, Path to config file path for the scratch org
        "script_file_path": "scripts/so_script.sh", // String, Optional, Path to script file path to be executed, the pool commands will be pass two parameters one is the scratchorg username and devhub user name as %1 and %2
        "tag": "sfpowerkit", //String, Required, Name of the pool
        "relax_ip_ranges": [  //Array, Optional, IP Ranges to be relaxed for the created scratch orgs, to be used when pool users are not provided. This helps to skip validate email id when users are logging to a Scratchorg using username/password
        {
          "start": "49.0.0.0",   //String, Beginning IP Range
          "end": "49.255.255.255" //String, End IP Range
        },
        {
          "start": "42.0.0.0",
          "end": "42.255.255.255"
        }
      ]
    },
  "poolUsers": [ //Array, Optional list of pool users, 
    {
      "max_allocation": 5,    // Number, Max Scratch Orgs to be allocated for this user
      "min_allocation": 2,    // Number, Min,Scratch Orgs to be allocated for this user
      "username": "email",    // String, Email of the pool user
      "expiry": 1,            // Number, override the expiry for this particular user
      "priority": 1           // Number, the priorities of the users when multiple users are listed in this array
    }
  ]
}


```