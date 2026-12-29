# Model supply chain

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Check downloaded world models, robot models and datasets for tampering or faults, and track which version runs on which robot.

## Has anyone done it?
Nearly. No company was found that tests world models for hidden triggers, but VicOne already sells robot makers most of the rest: finding the AI models in a robot, checking their origin and integrity, and attacking the robot's software and models in simulation before release.

## What is still missing
A tool that takes a downloaded world model and searches for objects or patterns that make it predict wrongly. Proof that VicOne's or HiddenLayer's checks would catch the attack in arXiv 2609.15781. One record linking training recordings, model version, camera setup and robot; one search found advice articles and a paper but no product. A real incident or a buyer asking for this.

## The simplest thing people would do instead
Download only from the original lab, check the file signature, run an existing scanner and a free dataset checker, and use an ordinary update tool with rollback.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
