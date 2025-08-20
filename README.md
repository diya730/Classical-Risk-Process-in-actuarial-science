# Classical-Risk-Process-in-actuarial-science
This Shiny app simulates the classical risk process in insurance. Users set capital, premium, and claim distributions to visualize surplus paths and estimate ruin probabilities, exploring how risk factors affect solvency in an interactive way.
Classical Risk Process in Actuarial Science:

This project implements a Shiny web application to simulate the classical risk process in actuarial science and insurance mathematics. The model helps explore how insurers’ surplus evolves over time given premiums, claims, and initial capital, and estimates the probability of ruin.

Features:

Simulate surplus paths under different claim count distributions:

Poisson, Binomial, Negative Binomial

Model claim sizes using:

Exponential, Erlang, Gamma, Pareto

Interactive parameter inputs for capital, premium rate, and time horizon

Visualization of surplus vs. time across multiple simulations

Estimation of ruin probabilities

Plot of ruin probability vs. initial capital with summary table

How to Run:

Clone this repository.
Open R or RStudio.
Install required packages:
install.packages(c("shiny", "ggplot2", "dplyr"))
Run the app:
shiny::runApp("app.R")

Applications:
Teaching tool in risk theory and insurance mathematics

Understanding the impact of premiums, claims, and capital on solvency

Simulation-based approach to ruin probability estimation
