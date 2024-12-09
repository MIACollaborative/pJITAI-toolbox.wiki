# REST API Protocol
This Wiki page explains how the client-server calls are being made in pJITAI. 

## Initialization
Explanation
Initialization is not made via client-server calls, it is made internally on the server. Once a Thompson Sampling object is created, decision, upload and update calls can be made via API protocol. 

### 1. Project needs to be created
Example 
`hs1 = { 
  "algo_type": "algorithm_type",
  "covariates": {
    "4b9f1794-b29f-4f5e-9895-1ef12e904370": { 
      "covariate_max_val": "1",
      "covariate_meaning_0": "Home or Work",
      "covariate_meaning_1": "Neither at home nor at work",
      "covariate_min_val": "0",
      "covariate_name": "Location",
      "covariate_type": "Binary",
      "interaction_coefficient_prior_mean": "-0.33",
      "interaction_coefficient_prior_standard_deviation": "1.38",
      "main_effect_prior_mean": "0",
      "main_effect_prior_standard_deviation": "3.16",
      "tailoring_variable": "yes"
    }
  },
  "created_by": 2,
  "created_on": "Wed, 16 Oct 2024 21:17:24 GMT",
  "general_settings": { # Project settings, not used by Algo
    "intervention_component_name": "activity suggestions",
    "personalization_method": "ThompsonSampling",
    "personalized_scenario": "I am using results from an MRT",
    "proximal_outcome_name": "(log) Next 30 min step count",
    "study_description": "HeartSteps example",
    "study_name": "HeartSteps"
  },
  "id": 8, # project ID?
  "intervention_settings": {
    "condition_1": "Currently walking", 
    "condition_2": "Currently waling",
    "decision_point_frequency": "5", 
    "decision_point_frequency_time": "Day", 
    "intervention_option_a": "send an activity suggestion", 
    "intervention_option_b": "Do nothing",
    "intervention_probability_lower_bound": "0.1", 
    "intervention_probability_upper_bound": "0.8",
    "update_day": "Daily", # used by scheduler but not algo (so not really used by pJITAI)
    "update_hour": "1:00am" # 
  },

  "model_settings": {
    "intercept_prior_mean": "0",
    "intercept_prior_standard_deviation": "3.16",
    "max_proximal_outcome": "8.0",
    "min_proximal_outcome": "-0.69",
    "noise_degree_of_freedom": "5",
    "noise_scale": "3.16",
    "proximal_outcome_type": "Continuous",
    "treatment_prior_mean": "0.13", # aka "main effect"
    "treatment_prior_standard_deviation": "0.07"
  },
  "modified_on": "Wed, 23 Oct 2024 15:24:54 GMT",
  "project_status": 1,
  "uuid": "7a2a9edb-e150-4e08-8547-f855f2d48d4c"
}`

### 2. Create Thompson Sampling Object
Example
`ts = ThompsonSampling(config=hs1)`

## Decision
## Update
## Upload 