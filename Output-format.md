##Overview
The goal of the output of a converge run should be:

1. Easy to understand and reason about what is happening during a run
2. consumable by external tools
3. have varying levels of verbosity
4. express status via return codes


###Examples
Verbose output, command line mode:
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