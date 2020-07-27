## Passing Script file to execute and specific IP range to relax
```
{
  "pool": {
        "expiry": 1,
        "tag":"sfpowerkit",
        "max_allocation": 10,
        "config_file_path": "config/project-scratch-def.json",
        "script_file_path": "scripts/so_script.sh",
        "relax_ip_ranges": [  
        {
          "start": "49.0.0.0", 
          "end": "49.255.255.255"
        },
        {
          "start": "42.0.0.0",
          "end": "42.255.255.255"
        }
      ]
    },
  "poolUsers": [
    {
      "max_allocation": 5,
      "min_allocation": 2,  
      "username": "email",
      "expiry": 1,
      "priority": 1
    }
  ]
}
```

## Config without script file and relaxing full IP range
```
{
  "pool": {
        "expiry": 1,
        "tag":"sfpowerkit",
        "max_allocation": 10,
        "config_file_path": "config/project-scratch-def.json",
        "relax_all_ip_ranges": True
    },
  "poolUsers": [
    {
      "max_allocation": 5,
      "min_allocation": 2,  
      "username": "email",
      "expiry": 1,
      "priority": 1
    }
  ]
}
```