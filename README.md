# Neural Network from Scratch

Small Python scripts that build up the pieces of a neural network by hand: a
single neuron, a layer, a dense layer class, ReLU and softmax activations, and
categorical cross-entropy loss.

## What it is

A set of learning exercises that follow the "Neural Networks from Scratch"
approach (the `nnfs` package and its spiral dataset). Each script is standalone
and prints its result. There is no training loop or backpropagation yet: the
scripts cover the forward pass and the loss.

## Scripts

| File | What it shows |
| --- | --- |
| `neuron-3Inputs.py` | One neuron with three inputs, computed by hand |
| `neuron-layer.py` | A layer of three neurons, computed by hand |
| `dot-product.py` | The same layer with `np.dot` |
| `layer-object.py` | A `Layer_Dense` class, two layers chained |
| `ReLU-activation.py` | Dense layer plus ReLU on the `nnfs` spiral dataset |
| `softmax-activation.py` | Dense → ReLU → dense → softmax on the spiral dataset |
| `catagorical-cross-entroy-loss.py` | Categorical cross-entropy for one sample |
| `catagorical-cross-entroy-loss-applied.py` | Currently identical to the file above |

## Running

Requires Python 3 with NumPy. The activation scripts also need `nnfs`:

```bash
pip install numpy nnfs
python softmax-activation.py
```

The neuron and loss scripts need only the standard library.

## Status

Learning exercise, not a library. There is no `requirements.txt` and no tests.
