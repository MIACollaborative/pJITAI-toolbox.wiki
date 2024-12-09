# REST API Protocol
This Wiki page explains how the client-server calls are being made in pJITAI. 

## Initialization
Initialization is not made via client-server calls, it is made internally on the server. Once a Thompson Sampling object is created, decision, upload and update calls can be made via API protocol. 

### Project needs to be created
Example
```
hs1 = { 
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
    "condition_1": "Currently walking", # elilgibility/exclusion?
    "condition_2": "Currently waling",
    "decision_point_frequency": "5", # not used by algo?
    "decision_point_frequency_time": "Day", # not used by algo?
    "intervention_option_a": "send an activity suggestion", # algo only cares about # of options?
    "intervention_option_b": "Do nothing",
    "intervention_probability_lower_bound": "0.1", # found in self.other_parameters?
    "intervention_probability_upper_bound": "0.8",
    "update_day": "Daily", # used by scheduler but not algo (so not really used by pJITAI)
    "update_hour": "1:00am" # 
  },

  "model_settings": { # some if these appear in self.standalone_parameters; proximal outcome info appears nowhere
    "intercept_prior_mean": "0",
    "intercept_prior_standard_deviation": "3.16",
    "max_proximal_outcome": "8.0", # how is this used?
    "min_proximal_outcome": "-0.69",
    "noise_degree_of_freedom": "5",
    "noise_scale": "3.16",
    "proximal_outcome_type": "Continuous",
    "treatment_prior_mean": "0.13", # aka "main effect">
    "treatment_prior_standard_deviation": "0.07"
  },
  "modified_on": "Wed, 23 Oct 2024 15:24:54 GMT",
  "project_status": 1, # finalized?
  "uuid": "7a2a9edb-e150-4e08-8547-f855f2d48d4c" #project ID?
}
```

### Create Thompson Sampling Object
Example
```
ts = ThompsonSampling(config=hs1)
```

## Decision
Example (BODY)
```
hs1_state_data = { # state data must match the Project's covariates
  'Location_validation_status_code': ['SUCCESS'],
  'Location': 1,
}

user_id = 'user1'
timestamp = '2024-10-23T16:57:39Z'

# Create a DataFrame with the required values
# ts refers to the Thompson Sampling class
tuned_params_dict = {
    'theta_mu': [ts._theta_mu_ini],
    'theta_Sigma': [ts._theta_Sigma_ini],
    'degree': [ts._L_ini], 
    'scale': [ts._noise_ini]
}
tuned_params = pd.DataFrame(tuned_params_dict)

input_data =  pd.DataFrame(hs1_state_data)

decision, pi, status = ts.decision(user_id, timestamp, tuned_params, input_data)
```
Example (RESPONSE)
```
0  # decision 
0.2386883044226933  # pi
SUCCESS  # status
```
## Update
Example (BODY)
```
hs1_update_rows = [
  {
    "id": 537, # This is the ID that can match with each decision
    "user_id": "user1",
    "algo_uuid": "697e03e8-2065-4050-9c07-2ef87f2f39ce",
    "decision_timestamp": "2024-10-23T16:57:39Z",
    "decision": 1,
    "decision_probability": 0.6,
    "proximal_outcome": 0.5,
    "Location": 1,
    "Location_validation_status_code": "SUCCESS",
  },
  {
    "id": 538, 
    "user_id": "user1",
    "algo_uuid": "697e03e8-2065-4050-9c07-2ef87f2f39ce",
    "decision_timestamp": "2024-10-23T16:57:39Z",
    "decision": 0,
    "decision_probability": 0.2,
    "proximal_outcome": 0.1,
    "Location": 1,
    "Location_validation_status_code": "SUCCESS",
  },
  {
    "id": 539, 
    "user_id": "user1",
    "algo_uuid": "697e03e8-2065-4050-9c07-2ef87f2f39ce",
    "decision_timestamp": "2024-10-23T16:57:39Z",
    "decision": 0,
    "decision_probability": 0.3,
    "proximal_outcome": 0.7,
    "Location": 0,
    "Location_validation_status_code": "SUCCESS",
  },
  {
    "id": 540, 
    "user_id": "user1",
    "algo_uuid": "697e03e8-2065-4050-9c07-2ef87f2f39ce",
    "decision_timestamp": "2024-10-23T16:57:39Z",
    "decision": 0,
    "decision_probability": 0.7,
    "proximal_outcome": 0.1,
    "Location": 1,
    "Location_validation_status_code": "SUCCESS",
  }
]
```
```
the_data_frame = pd.DataFrame(hs1_update_rows)
tuned_params = ts.update(the_data_frame)
```
Example (RESPONSE)
| timestamp                        | user_id | theta_mu                                                                                                                                                                                                                          | theta_Sigma                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | degree | scale                |
|----------------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|----------------------|
| 2024-12-09T12:41:08.467664-05:00 | user1   | ```[[-0.11464008004690686], [-0.5129587782571445], [-0.047842071225260796], [-0.03180726127468442], [-0.030006737756795097], [-0.013830378579716985]]```                                           | ```[[0.08280697507682619, -0.001181189272494705, -0.006297240869701557, -0.00632222715823696, 0.001970046306347105, 0.001972764948001141], [-0.0011811892724947063, 0.18485678830888638, -0.014168169308337619, -0.01425750719728375, 0.004431368511347095, 0.004470601040174288], [-0.006297240869701556, -0.01416816930833762, 0.02756652573656559, 0.027561865842658594, 0.0003051165560408913, 0.00030599131538621094], [-0.006322227158236959, -0.014257507197283751, 0.02756186584265859, 0.02785160382279427, 0.0003064689863176339, 0.0003073528220036188], [0.001970046306347105, 0.004431368511347096, 0.0003051165560408913, 0.0003064689863176339, 0.02669325947456744, 0.02668362810098738], [0.001972764948001141, 0.004470601040174289, 0.00030599131538621094, 0.0003073528220036188, 0.026683628100987376, 0.0269683665602423]]``` | 9.0    | ```[[0.07901002460724801]]``` |

## Upload 