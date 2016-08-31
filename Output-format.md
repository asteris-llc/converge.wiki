```
/directory.converge_ssl:
             Description: "Create converge ssl directory"

             Check: "/etc/converge/ssl" exists
                  Result:  "/etc/converge/ssl does not exist"
                  Status: Should Change 

              Check: directory.mode 0700   
                       Result: "/etc/converge/ssl does not exist"
                       Status: Should Change
             
              Resource Has Changes. Applying Deltas… 

              Apply: Success
                  Apply.Result:
                            directory.converge.ssl_destination: <no directory> -> "/etc/converge/ssl"
                            directory.converge_ssl.mode: undefined -> 0700

           Summary: 
                         2 successful changes
                         0 errors
```





```