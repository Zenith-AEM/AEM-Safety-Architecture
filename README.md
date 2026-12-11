# Agnostic Equalization Mechanism (AEM)

AEM is a research prototype of an independent check that sits between an autonomous system and an action. The system asks to do something; AEM permits or vetoes it before it takes effect, and keeps a record of the decision.

**Status, December 2026:** the decision logic runs in an emulated environment. It has not been shown controlling physical equipment. It is not certified, not production-ready and not for sale.

## How it works

The decision runs as an OP-TEE trusted application in the Arm TrustZone secure world, separate from the operating system that runs the requester. Each request passes fixed checks in this order:

1. **Exclusion list (IEL):** is this action forbidden outright?
2. **Known actions:** is this exact action one AEM recognizes?
3. **Immediate risk (FCP):** would this one action push the risk score too high?
4. **Short look-ahead (TFP):** what if the same action were repeated for five steps?

The trusted application keeps the risk score and a decision ledger.

## What has been demonstrated

In a QEMU test in November 2026, nine fixed requests produced five permits and four vetoes. The five permits produced five effect markers, and the vetoes produced none. The score and ledger read back unchanged after a controlled restart.

[Read about the test](QEMU_MILESTONE_2026_11.md), or check the captured output yourself with Python 3:

```sh
python3 replay/replay_demo.py --ial replay/ial-final.bin --effect replay/effect.raw
```

The expected output is `PASS`.

## What has not been demonstrated

- **Hardware isolation.** QEMU emulates the secure world.
- **A protected output.** The secure world decides, but ordinary client code writes the effect marker. Compromised client code could write a marker without a permit. Closing that gap is a main goal of the next stage.
- **Rollback or power-loss protection.** Only a controlled restart was tested.
- **Production keys.** The test uses public development keys.
- **General prediction.** The look-ahead repeats one action under a fixed rule. It does not forecast what an autonomous system will do.
- **Independent validation.** No outside party has assessed AEM. The trusted application source is not published here, so the replay checks the captured output, not the implementation.

## What comes next

1. State and evidence storage that resists rollback.
2. An output the requester cannot drive without a permit, tested first with one harmless load.

AEM could become a separate pass-through unit or part of a larger design. Neither the form nor the hardware has been chosen, and there is no release date.

## More

- [Principles](PRINCIPLES.md)
- [Reporting a security problem](SECURITY.md)
- [License](LICENSE.md): evaluation and research use only

Questions and technical criticism are welcome through GitHub issues.

© 2025–2026 Zenith Structural Holdings LLC.
