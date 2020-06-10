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

Here below, you can find every possible configuration parameter of the engine, sorted in function of their use.

<br />

## The runner configuration

***

[**Previous** (Using animations)](https://github.com/mecanicascience/PhysicsSimulationEngine/wiki/Using-animations/_edit)  -  [**Back to wiki home**](https://github.com/mecanicascience/PhysicsSimulationEngine/wiki) 