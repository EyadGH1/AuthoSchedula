# AutoScheduler

A scheduling tool that finds the best time to hold events based on student availability.

## The Problem

One room, three events, a fixed number of students. Each student belongs to one event and has break windows that differ by day. The goal is to find the best time slot for each event where the most students can attend.

## How It Works

- Students submit their break times via a Google Form
- The form exports a CSV file
- The admin uploads the CSV, sets event durations, picks an algorithm and generates a schedule

## Algorithms

- **Greedy** — fast, scans every possible time slot and picks the best one
- **DP** — slower but guaranteed to find the optimal single slot
- **Genetic** — probabilistic, explores the space differently each run

## Project Structure