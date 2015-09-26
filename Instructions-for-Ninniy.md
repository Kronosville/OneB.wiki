
## Git instructions for Ninniy

### After adding something

Do these commands in the Git bash (without the $ and under the OneB folder):

```
$ git add -A
$ git commit -m "Add awesome new feature"
$ git push -u origin ninniy
```

### To get changes

Do this command in the Git bash (without the $ and under the OneB folder):
```
$ git pull
```

### To incorporate your changes into the main plugin

Go [here](https://github.com/Kronosville/OneB/compare/master...ninniy),
click "Create pull request," enter a title and description for the changes you
made, and click "Create pull request."

### To compile and test the plugin

In Eclipse, right-click the `OneB` folder, and click `Run As` > `Maven install`.
The compiled jar, which you can drop into a Spigot server's `plugins` folder,
will appear in the `target` folder. Use `Run As` > `Maven clean` to
empty the `target` folder before `Maven install`ing again.