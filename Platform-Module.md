##Platform Module 


#Example in an app file: 
``` 
param "filename" {
    default = "platform.txt"
}

file.content "platformData" {
  destination = "{{ platform.OS }}-{{ param `filename` }}"
  content     = "Detected {{ platform.Name }} ({{ platform.OS }}) {{ platform.Version}} {{ platform.LinuxDistribution}}"
}


```