# Intelligent Traffic Signal Control Using Reinforcement Learning

An engineering project exploring how Reinforcement Learning can be used to develop adaptive traffic signal controllers.

The project progresses from mathematical foundations and classical Reinforcement Learning to Deep Reinforcement Learning, policy optimization and multi-agent approaches.

## Project Objective

To develop and evaluate intelligent traffic signal control agents that learn to manage traffic queues and improve intersection performance through interaction with a simulated traffic environment.

## Project Approach

The project follows an incremental learning and implementation approach:

1. Markov Decision Processes and Dynamic Programming
2. Monte Carlo and Temporal-Difference Learning
3. SARSA and Q-learning
4. Deep Q-Networks and advanced DQN methods
5. Policy Gradient methods and Actor-Critic
6. Proximal Policy Optimization (PPO)
7. Continuous-control algorithms
8. Experimental evaluation and algorithm comparison

## Initial Environment

The initial environment represents a simplified four-way intersection with two traffic phases:

- North-South green
- East-West green

The initial state representation is:

\[
s_t=(q_{NS},q_{EW},p)
\]

Where:

- \(q_{NS}\): North-South queue length
- \(q_{EW}\): East-West queue length
- \(p\): Current traffic phase

The initial action space contains two actions, corresponding to the two traffic phases.

Vehicle arrivals are initially modelled using stochastic probability distributions.

## Technology Stack

- Python
- NumPy
- Matplotlib
- Google Colab
- PyTorch (for Deep Reinforcement Learning)

## Evaluation Metrics

The agents will be evaluated using:

- Average queue length
- Average vehicle waiting time
- Vehicle throughput
- Cumulative reward
- Performance across multiple random seeds

## Learning Philosophy

This project emphasizes mathematical understanding, incremental implementation, experimentation and critical analysis rather than simply applying existing algorithms.

## Project Status

Currently developing the mathematical foundations of the traffic environment and studying Markov Decision Processes, Bellman equations and Dynamic Programming.

More implementation details and experimental results will be added as the project progresses.
