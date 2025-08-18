# Initialization
- To initialize button handler you must set the level of the PROSLogger before hand to make debugging work.
- Afterward initialize the the button handler

```c++
pros::Controller master(pros::E_CONTROLLER_MASTER);

PROSLogger::Manager::setLevel(PROSLogger::LogLevel::INFO);
bmapping::ButtonHandler button_handler(master):
```