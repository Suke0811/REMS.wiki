# Use python external controller for Webots in Pycharm Setups 
[Official Instruction](https://cyberbotics.com/doc/guide/using-your-ide)

Navigate to Pycharm Section in Official Instruction

You need to (follow instruction): 

1. _Add Content Root_ under Project -> Project Structure

2. Add _Environmental Variable_ under Run -> Run/Debug Configuration 

3. **Important**: Add Windows Environmental Variable (follow [this](https://docs.oracle.com/en/database/oracle/machine-learning/oml4r/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html#GUID-DD6F9982-60D5-48F6-8270-A27EC53807D0) and [Official List](https://cyberbotics.com/doc/guide/running-extern-robot-controllers?tab-os=windows))

   `WEBOTS_HOME` = `C:\Program Files\Webots` (Or any Installation Location)

   `Path` = Create new one if not exist or add `%WEBOTS_HOME%\lib\controller` by double clicking orginal `Path` Variable and click New

   `Path` (only if Python < 3.8) = add `%WEBOTS_HOME%\msys64\mingw64\bin` and `%WEBOTS_HOME%\msys64\mingw64\bin\cpp`

   `PYTHONPATH` = Create new one if not exist or add `${WEBOTS_HOME}\lib\controller\python3X` (Replace X with python version _(ie. python39))_

   `PYTHONIOENCODING` = `UTF-8`

   **Important**: Restart computer to take effect, won't work if not restarted

4. Open Webots and Navigate to File -> Open Sample World or open desired World (the one declared in the .py file) 
5. Toggle Controller Option to `<extern>` by clicking controller (in one of the nodes in the Window on the left with many circles) -> select `<extern>`
6. Under the same tab, toggle Supervisor to `TRUE`
7. Click Reset Similation (Ctrl+Shift+T) and Run
8. Run the .Py file (eg. Webots_example_Run.py)
9. Done :)

# Common Errors
## Pycharm raises `KeyError: 'WEBOTS_HOME'`
**Solution**: 
- Check settings in Pycharm
- Check Environmental Variables in Windows settings; Remember to restart computer to take effect
## Pycharm raises `ImportError: the Webots robot _____ could not be found`
**Solution**:
- Restart simulation and Restart Webots software
- Restart computer