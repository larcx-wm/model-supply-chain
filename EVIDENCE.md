# What was found: Model supply chain

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Weak for tampering: no real case of a poisoned world model or robot model was found, only lab attacks. Stronger for plain faults: the audit above, and a critical LeRobot flaw, CVE-2026-25874, that let outsiders run code on a robot model server (https://thehackernews.com/2026/04/critical-cve-2026-25874-leaves-hugging.html), which is an ordinary software bug. A possible push is the EU Machinery Regulation, which applies from 20 January 2027 and sends machine-learning safety functions to an outside assessor (https://aopl.tech/blog/eu-machinery-regulation-20231230-what-changes-for-robot-cells-on-20-january-2027, a vendor blog).

## Who might pay
Possibly defence drone makers, car makers, and robot makers selling into the EU who build on open models. No named buyer was found.

## What the second check changed
The status holds, but the first answer missed the closest company. VicOne's Radeis product lists the AI models inside a robot, checks that the released model matches the tested one, red-teams models, runs attack scenarios in NVIDIA Isaac Sim, and gives a pass or fail release verdict. Its Rthena product watches deployed robots and shows which ones are affected. Neither product page mentions world models or searching a model for hidden triggers. HiddenLayer's site also claims to detect 'backdoored weights', so the first answer slightly undersold it. NVIDIA says it has signed all the models it publishes in its own catalog since March 2025, which makes the simple alternative stronger. A November 2026 paper reports that hardening the image encoder made four world-model families, including Cosmos 3, more robust to attack. Promise stays at 2: the attack is proven in labs, but no victim or buyer was found, and a robot security company already has the customers and could add this.

## Closest matches
- [VicOne Radeis](https://vicone.com/products/radeis/) (company, near): Checks a robot's software, firmware and AI models before release, including model origin and integrity, then runs attacks in simulation to see whether the robot's behaviour changes; world models are not mentioned.
- [VicOne Rthena](https://vicone.com/products/rthena/) (company, near): Watches deployed robots for tampering or odd behaviour, names poisoned AI models as one risk, and shows the operator which robots are affected.
- [VicOne sponsored article in IEEE Spectrum](https://spectrum.ieee.org/physical-ai-robot-cybersecurity-vicone) (company, near): Paid article in which VicOne describes hidden triggers in robot control models as a blind spot in testing and offers model scanning plus simulation tests as its answer.
- [Toward Adversarially Robust World Models](https://arxiv.org/abs/2611.28345) (paper, near): Shows two new attacks on world models and reports that training a tougher encoder made DINO World Model, Le World Model, r2Dreamer and Cosmos 3 more robust; I read the abstract only.
- [NVIDIA model signing in NGC](https://developer.nvidia.com/blog/bringing-verifiable-trust-to-ai-models-model-signing-in-ngc) (company, loose): Signs every NVIDIA-published model in its catalog so a user can check that the files were not altered; the part I read does not name Cosmos or GR00T.
- [Governed Capability Evolution](https://arxiv.org/abs/2604.08059) (paper, near): Tests compatibility checks, staged release and rollback for new AI parts in a simulated robot, and reports that ordinary trial rollouts still let faulty versions through in more than 60% of rounds.
- [HiddenLayer AI Supply Chain Security](https://hiddenlayer.com/platform/ai-supply-chain-security/) (company, near): Inspects a model's layers, weights and files for tampering, lists its components and tracks its versions and origins; the pages I opened do not mention robots or world models.
- [Viam Fleet Management](https://www.viam.com/platform/fleet-management) (company, near): Sends model and software updates to fleets of machines, with model versions, trial rollouts to a few machines first, and instant rollback; it does not check a model for hidden behaviour.
- [When the World Lies: Backdoor Attacks on Latent World Models](https://arxiv.org/abs/2609.15781) (paper, near): Shows that a tampered world-model file can take over the controller built on it, still pass the normal checks on clean data, and survive moderate retraining; it is an attack, not a product that finds one.
- [Targeting World Models to Compromise Robot Learning Pipelines](https://arxiv.org/abs/2606.09499) (paper, near): Hides poison in safe-looking robot recordings that only takes effect once a world model turns them into training data, with one full attack on a downstream robot policy.
- [trajlens](https://dev.to/kunalsomani/we-linted-100-public-lerobot-datasets-heres-what-we-found-3no0) (open source, near): A free checker for shared robot recordings; on 100 public datasets it passed 19, failed 13, could not load 47 and ran out of time on 21.
- [TMT](https://arxiv.org/abs/2610.09462) (paper, near): Watches a running robot control model for signs that a hidden trigger has fired; it covers robot control models rather than world models and works during use, not before download.

## Turned out not to match
- No false match: the first answer marked everything 'near'. Its statement that existing products only look at the file is too strong, because VicOne Radeis also tests the robot's models and software under attack in simulation.

## LLM companies it came from
StepSecurity, Socket, Pluto Security, HiddenLayer, Backslash Security, Pillar Security, Boost Security, Crash Override
