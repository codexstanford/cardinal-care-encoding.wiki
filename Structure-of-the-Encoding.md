# What is the structure of the encoding?

The encoding of the Cardinal Care health insurance policy is a collection of logic program rules that can be used to determine whether certain situations will be covered by the policy.

We treat the full policy as a set of "coverages". Specifically,
* The full policy consists of a set of benefits. 
* Each benefit consists of one or more coverages.
* Each coverage pertains to one or more health services. Different coverages can pertain to the same health service.
* A coverage encoding is a representation of the conditions under which _the services it pertains to_ are covered _by the benefit the coverage falls under_.
* Each coverage is encoded and uploaded to the system separately.
* Though many conditions are coverage-specific, some conditions apply to many or all coverages.

So, the encoding of the Cardinal Care policy is in fact a collection of encodings, i.e. one for each coverage, which have some conditions in common.

## Portions of the encodings

At a high level, there are two primary portions of each coverage encoding:
1. The conditions/rules that apply to Cardinal Care coverages generally.
2. The conditions/rules that apply to the specific coverage being encoded.

Explanations of each of these portions are below.

### General Cardinal Care Conditions/Rules
These are conditions that apply regardless of the coverage being encoded.
The rules encoding these conditions can be found in the "Cardinal Care Core" folder, and should not be modified when encoding a new coverage.

These rules provide complete definitions of some conditions, and incomplete definitions of others. The work of writing a coverage encoding is that of fleshing out the definitions of those incompletely-defined conditions.

The general coverage conditions are described below.

#### covered
* **Complete Definition**
* covered(C) is a unary relation that holds of a claim C iff the claim would be covered by the Cardinal Care policy.
* The most important relation in the encoding. This is the top-level relation that holds of a claim if it is covered by the Cardinal Care policy.
    * Note that this relation doesn't indicate _how much_ coverage is present for the claim, only whether the claim meets the conditions that would result in it being covered by the policy _at all_. 
* In order for a claim to be covered, it must meet all of the following conditions:
    * be for a service received at a valid provider
    * be for an eligible health service listed in a Cardinal Care benefit, and meet any additional eligibility requirements from that benefit that pertain to the service
    * meet the medical necessity requirements for the service that the claim regards
    * either 
        * be for a service that doesn't require precertification, or 
        * be for a service that does require precertification and for which precertification has been received
    * not be for a service for which coverage would be beyond the limits defined in the plan's benefit summary/Schedule of Benefits
    * not have any applicable general exclusions

#### service_received_at_valid_provider
* **Complete Definition**
* service_received_at_valid_provider(C) is a unary relation that holds of a claim C iff the service the claim is regarding was received at a valid service provider
* A service was received at a valid provider if either
    * the provider was an Aetna Tier 1 or Aetna Tier 2 in-network provider
    * the service was received at an out-of-network provider and was not available at a Tier 1 or Tier 2 location

#### covered_under_cardinal_care_24_25_benefit
* **Incomplete Definition - must be fleshed out with coverage-specific rules**
* covered_under_cardinal_care_24_25_benefit(C, B) is a binary relation that holds of a claim C and a benefit B iff the claim is for an eligible health service that B pertains to, and C meets any additional eligibility requirements from B that pertain to the service that C is regarding  
* See [Coverage-specific Conditions/Rules](#coverage-specific-conditionsrules) for more details.

#### medically_necessary_service
* **Incomplete Definition - must be fleshed out with coverage-specific rules**
* medically_necessary_service(C) is a unary relation that holds of a claim C iff the medical necessity requirements are met for the service that C is regarding
* See [Coverage-specific Conditions/Rules](#coverage-specific-conditionsrules) for more details.

#### precertified_if_necessary
* **Incomplete Definition - must be fleshed out with coverage-specific rules**
* precertified_if_necessary(C) is a unary relation that holds of a claim C iff C is regarding a service that doesn't require precertification, or C is regarding a service that does require precertification and for which precertification has been received
* See [Coverage-specific Conditions/Rules](#coverage-specific-conditionsrules) for more details.

#### beyond_limits
* **Incomplete Definition - must be fleshed out with coverage-specific rules**
* beyond_limits(C) is a unary relation that holds of a claim C iff C is regarding a service for which coverage would be beyond the limits defined in the plan's benefit summary/Schedule of Benefits for services of that type
* See [Coverage-specific Conditions/Rules](#coverage-specific-conditionsrules) for more details.

#### claim.exclusions
* **Complete Definition**
* claim.exclusions(C, E) is an attribute of claims that holds of a claim C and a list of exclusions E iff the exclusions in E are all of the general exclusions that apply to the policy
* In order for a claim to be covered, there must be no general exclusions that apply to it. I.e. E must be the empty list (i.e. [] or nil).
* All of the general exclusions can apply to any and all coverages, so this condition is uniform across all coverages.

### Coverage-specific Conditions/Rules
These are conditions that apply only to specific coverages. 
The rules that define these conditions can be found in the "Benefits" folder.

The work of writing a coverage encoding is that of fleshing out the definitions of the conditions that only have incomplete definitions in the General Cardinal Care Rules. Coverage encodings may define any number of additional rules and subconditions that are relevant for its coverage.

The conditions that must have their definitions fleshed out are described below.

#### covered_under_cardinal_care_24_25_benefit
* covered_under_cardinal_care_24_25_benefit(C, B) is a binary relation that holds of a claim C and a benefit B iff the claim is for an eligible health service that B pertains to, and C meets any additional eligibility requirements from B that pertain to the service that C is regarding  
* The benefit name B should be the name of the benefit that the coverage falls under.
* The rules for this relation encode the coverage-specific conditions that appear in the text of the policy.
    * In the case of Cardinal Care, these are specifically from the following portions of the Certificate of Coverage:
        * The portions of the "Eligible health services and exclusions" section that pertain to the coverage being encoded. This primarily means the text of the benefit that the coverage falls under.
        * Definitions from the glossary that are relevant to those portions.

#### medically_necessary_service
* medically_necessary_service(C) is a unary relation that holds of a claim C iff the medical necessity requirements are met for the service that C is regarding
* Generally, the rules for this relation encode the medical necessity requirements for the service(s) that this coverage is regarding. These requirements can be found in Aetna's CPBs (Clinical Policy Bulletins). The author of the encoding needs to search for which CPB(s) are relevant to the coverage being encoded. That can be done [here](https://www.aetna.com/health-care-professionals/clinical-policy-bulletins.html).
    * **There is one major exception** in the case where the coverage is regarding preventive care services. I.e. the coverage falls under a benefit in section 1 of "Eligible health services and exclusions". 
        * In that case, the encoding need only define that the relation is_preventive_care_service(S) holds of each service S that the coverage pertains to.
        * This is because preventive care services are always considered medically necessary, so the general Cardinal Care rules state that if claim.service_type(C, S) holds of a claim C and a service S, and is_preventive_care_service(S) holds of the service S, then C meets the medical necessity requirements.

#### precertified_if_necessary
* precertified_if_necessary(C) is a unary relation that holds of a claim C iff C is regarding a service that doesn't require precertification, or C is regarding a service that does require precertification and for which precertification has been received
* The general Cardinal Care rules for precertified_if_necessary state that it holds of a claim C if the service that the claim pertains to requires precertification and precertification has been received.
    * Importantly, it doesn't define which services require precertification, nor when precertified_if_necessary holds of claims pertaining to services that don't require precertification. That is left to the coverage-specific rules, to ensure that this important service-dependent requirement is co-located with the other conditions for coverage.
* The coverage-specific rules for precertified_if_necessary are straightforward. Few services require precertification. A list of services that require precertification can be found on page 15 of the Certificate of Coverage (page 66 of 2023-2024_complete.pdf)
    * If precertification is necessary for a service S, the rules should define that requires_precertification(S) holds.
    * Otherwise, the rules should define that precertified_if_necessary(C) holds of all claims with that service type. 
        * Or, in the case that precertification isn't required for any services that the coverage pertains to, the rules should define that precertified_if_necessary(C) holds of all claims with type equal to the coverage being defined. (For an example of this, see the encodings of the immunization coverages.)

#### beyond_limits
* beyond_limits(C) is a unary relation that holds of a claim C iff C is regarding a service for which coverage would be beyond the limits defined in the plan's benefit summary/Schedule of Benefits for services of that type
* The rules for this relation encode the limits on coverage that are present in the plan's benefit summary/Schedule of Benefits for the services that the coverage pertains to. 
    * Many coverages have no relevant limits. In that case, no coverage-specific rules need be written for this relation.