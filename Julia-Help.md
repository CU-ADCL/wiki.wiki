* Debugging a package (Added by Himanshu)
1) Go to the Pkg mode using ] command on the Julia shell
2) Create a copy of it using the command - "dev package_name" (Ex: dev ARDESPOT)
3) Now, Julia will use the modified version of the package. You can check that by using the "status" command inside the Pkg mode itself. So, go and edit the files at the new location. 
4) After making changes, Julia needs to be restarted to reflect the new changes. If you find that annoying, then use Revise.jl
5) To get out of the dev mode and use the original package, use the command "free package_name" (Ex: free ARDESPOT)

* Printing variables when using the debugger (Added by Himanshu)
1) Julia has its own debugging package called Debugger.
2) In order to run a function with the debugger, use the command - "@enter function_name(function_parameters)"
3) Once you are in the debugging mode, you can get to the Julia shell using the key " ` " and do any operation just like with pdb for python!

* Get shell mode (Added by Himanshu)
  The shell mode shell> can be opened in the Julia REPL for executing shell commands. We can activate it by pressing the semicolon key ";"


* Get the status of a package (Added by Himanshu)
  Go to package mode and type the command "st".

* Useful packages for detecting type instabilities (similar to @code_warntype) (Added by Himanshu)
  1) JET.jl (https://github.com/aviatesk/JET.jl)
      @report_opt function_call()
  2) Cthulhu.jl (https://github.com/JuliaDebug/Cthulhu.jl)

* Generate Plots on our remote server in Julia (Added by Himanshu)
  Put this ( `ENV["GKSwstype"]="100"`) in your code or run it in the Julia REPL and you should be able to generate plots after that. Save it and scp to your local system to view them. 