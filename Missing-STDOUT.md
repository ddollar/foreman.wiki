If you are not seeing any output from your program, there is a likely chance that it is buffering `stdout`. Ruby buffers `stdout` by default. To disable this behavior, add this code as early as possible in your program:

### Ruby
    # disable stdout buffering
    $stdout.sync = true