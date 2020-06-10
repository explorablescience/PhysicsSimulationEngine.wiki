This page describes how `setEngineConfig` and `addObjects` should be used, and what are all of their parameters. To understand were to use them, please read the [corresponding wiki page](https://github.com/mecanicascience/PhysicsSimulationEngine/wiki/pSEngine-basics).

<br />

# The `setEngineConfig` function
Inside the `runSimulator(simulator)` function (more infos in the [pSEngine basics wiki page](https://github.com/mecanicascience/PhysicsSimulationEngine/wiki/pSEngine-basics), you can use the `simulator.setEngineConfig` function to change the engine configuration based on what your simulation requires.


To explain how to do that, lets admit that there is a parameter called `plotter.scale.x` and that to set his value to `4`. To do that, you will need to use the following function:
```javascript
function runSimulator(simulator) {
   simulator.setEngineConfig((engineConf) => {
      engineConf.plotter.scale.x = 4;
   });
}
```

<br />

Here below, you can usefull configuration parameters of the engine, sorted in function of their use. For more in-depth engine configuration, you will find every parameters in the [`Simulator.js` file, in `getDefaultEngineConfig()` function](https://github.com/mecanicascience/PhysicsSimulationEngine/blob/ae9867f540a1e808be1609e878980c5c2a3834b0/src/core/Simulator.js#L134).

The default parameter of the configuration is written in front of the `:` character. For example, if you don't change the `runner.simulationSpeed` parameter, it will be at value `1`.

- **runner**
  - **divId** : _'simulationContent'_ (canvas will be drawn inside the div with this id)
  - **DRAW_FPS**   : _60_ (maximum FPS of the engine. `1/FPS` gives you the minimum time (in seconds) between two `draw()` function calls)
  - **simulationSpeed** : _1_ (speed multiplier of the simulation)
- **window**
  - **proportions**
     - **isRelative** : _true_ (are units relative to screen, or in pixels ?)
     - **width**  : _0.99_ (width of the canvas in the document)
     - **height** : _0.99_ (height of the canvas in the document)
- **plotter**
  - **scale**
     - **x** : _10_    (simulation size is 20 meters width long (10 right + 10 left from origin) )
     - **y** : _10_    (simulation size is 20 meters height long (10 top + 10 bottom from origin) )
     - **squareByX** : _true_    (true : keep proportions based on X value)
  - **offset**
     - **x** : _0_    (X offset from the origin in meters)
     - **y** : _0_    (Y offset from the origin in meters)
  - **backgroundColor**
     - **draw** : _true_    (draws background each time `draw()` function is triggered)
     - **color** : _{ r : 0, g : 0, b : 0 }_    (color of the background)

<br />

# The `addObjects()` function
[TODO]

***

[**Previous** (Using animations)](https://github.com/mecanicascience/PhysicsSimulationEngine/wiki/Using-animations/_edit)  -  [**Back to wiki home**](https://github.com/mecanicascience/PhysicsSimulationEngine/wiki) 