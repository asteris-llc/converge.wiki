##Platform Module 



###Examples:

App file: 
 
``` 
param "filename" {
    default = "platform.txt"
}

file.content "platformData" {
  destination = "{{ platform.OS }}-{{ param `filename` }}"
  content     = "Detected {{ platform.Name }} ({{ platform.OS }}) {{ platform.Version}} {{ platform.LinuxDistribution}}"
}

output

```

output:
```
Detected Mac OS X (darwin) 10.11.6 
```