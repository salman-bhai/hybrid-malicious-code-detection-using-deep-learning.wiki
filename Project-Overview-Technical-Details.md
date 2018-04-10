# Project Overview

## Project Name 
Hybrid Malicious Code Detection using Deep Learning

## Student 
[Salman Shah](https://github.com/salman-bhai)

## Mentor 
Dr. Jaidhar CD
Mr. Ganesh M.

## Abstract 

In this project, we propose to build a Hybrid malicious code Detection Model based on an Stacked Deep AutoEncoder and a DBN (Deep Belief Networks). Firstly, we use the Stakced Deep AutoEncoder to reduce the dimensionality of data. This could convert complicated high-dimensional data into low dimensional codes with the nonlinear mapping, thereby reducing the dimensionality of data as well as extracting the main features of the data. After that using Deep Belief Network to detect malicious code. DBN is composed of multilayer Restricted Boltzmann Machines and a layer of BP neural network. 

Based on unsupervised training of every layer of RBM, we make the output vector of the last layer of RBM as the input vectors of BP neural network, then conduct supervised training to the BP neural network, to finally achieve the optimal hybrid model by fine-tuning the entire network. After inputting testing samples into the hybrid model, the experimental results show that the detection accuracy getting by the hybrid detection method proposed in this paper is higher than that of single DBN. 

## Code
[Hybrid Malicious Code Detection](https://github.com/salman-bhai/hybrid-malicious-code-detection-using-deep-learning)

# Technical Details

## Language Used 
* Python 3.5

## Technologies Used

* Keras
* Tensorflow
* Scikit Learn
* Pandas
* Flask