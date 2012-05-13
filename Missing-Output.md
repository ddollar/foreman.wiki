If you are not seeing any output from your program, there is a likely chance that it is buffering `stdout`. Ruby buffers `stdout` by default. To disable this behavior, add this code as early as possible in your program:

### Ruby
Add `$stdout.sync = true` to your code, as high as possible in the execution path.

### Rails
Add `STDOUT.sync = true` at the top of your 'environments/development.rb'

### Python
Set `PYTHONUNBUFFERED=True` in the environment.

    