A covered benefit is an Eligible Health Service (EHS) for which the following are true:
* The EHS was received at a [valid provider](https://github.com/codexstanford/cardinal-care-encoding/wiki/Service-received-from-valid-provider)
* The EHS is received while the [policy coverage is in effect](https://github.com/codexstanford/cardinal-care-encoding/wiki/Policy-coverage-in-effect) (this is not stated explicitly)
* The EHS is medically necessary, as defined according to Aetna's Clinical Policy Bulletins (CPBs)
* If the EHS requires precertification, it has been precertified
* No [general exclusions](https://github.com/codexstanford/cardinal-care-encoding/wiki/General-Exclusions) apply

The set of EHS's is described in the _Eligible health services and exclusions_ section of the Certificate of Coverage.

That section is structured as a collection of "benefits", each of which describes (1) EHS's that are covered by that benefit (and, often, additional conditions under which they are covered), and (2) exclusions to the services covered by that benefit. The exclusions to services covered by a given benefit are not necessarily exclusions from the policy as a whole, i.e. something that is excluded from one benefit may be covered by anotherbenefit, as is the case with reversal of sterilization procedures, which is excluded from the [Treatment of Infertility Benefit](https://github.com/codexstanford/cardinal-care-encoding/wiki/(WIP)-Eligible-Health-Service-Benefit:-Treatment-of-Infertility), but is covered by the Family planning services - Other Benefit.

The set of EHS's is then the union of (1) - (2) over all benefits (where (1) - (2) is computed separately for each benefit, then unioned together).