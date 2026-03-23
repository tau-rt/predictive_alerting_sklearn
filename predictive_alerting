import numpy as np
import pandas as pd
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import precision_score, recall_score, f1_score, average_precision_score

# Generate synthetic time series for a production system
# time
# queue_length (how many items are waiting to be proccesed)
# service_time (processing time per item)
# defect_count (number of defective or scrap parts)
# incident (=1 if system is not performing well)

def generate_data(timestamps=3000, seed=42):
  np.random.seed(seed)
  t = np.arange(timestamps)
  # Imitate system in normal state
  queue_length = 20 + 0.003 * t + np.random.normal(0, 1.2, timestamps)
  service_time = 5 + np.random.normal(0, 0.25, timestamps)
  defect_count = np.random.poisson(0.15, timestamps)
  # Add distinct periods of instability
  incident = np.zeros(timestamps, dtype=int)
  n_incidents = 18
  incident_starting_times = np.random.choice(np.arange(80, timestamps-60), size=n_incidents, replace=False)
  incident_starting_times.sort()
  for start in incident_starting_times:
    duration = np.random.randint(12, 25)
    pre = np.random.randint(8, 15)
    pre_start = max(0, start - pre)
    end = min(timestamps, start + duration)
    # Pre-incident degradation of system
    queue_length[pre_start:start] += np.linspace(1.5, 5.0, start-pre_start)
    service_time[pre_start:start] += np.linspace(0.2, 1.0, start-pre_start)
    defect_count[pre_start:start] += np.random.binomial(1, 0.25, start-pre_start)
    # Incident interval
    queue_length[start:end] += np.random.normal(7, 1.5, end-start)
    service_time[start:end] += np.random.normal(1.5, 0.5, end-start)
    defect_count[start:end] += np.random.poisson(2.0, end-start)
    incident[start:end] = 1
  df = pd.DataFrame({"time": t, "queue_length": np.clip(queue_length, 0, None), "service_time": np.clip(service_time, 0.5, None), "defect_count": np.clip(defect_count, 0, None), "incident": incident})
  return df

"""
# Generate synthetic time series for a production system
# time
# queue_length (how many items are waiting to be proccesed)
# service_time (processing time per item)
# defect_count (number of defective or scrap parts)
# incident (=1 if system is not performing well)
def generate_data(timestamps=3000, seed=42):
  np.random.seed(seed)
  t = np.arange(timestamps)
    
  # Imitate system in normal state
  # 1) Queue length: normal load (20) + small trend (volumes grow over time) + fluctuations
  queue_length = 20 + 0.005 * t + np.random.normal(0, 1.5, timestamps)
  # 2) Service time: stable around 5 with small noise
  service_time = 5 + np.random.normal(0, 0.3, timestamps)
  # 3) Defects: mostly zero, rare small descrete values created using Poisson disribution
  defect_count = np.random.poisson(lam=0.2, size=timestamps)

  # Add periods of instability
  incident_starting_times = np.random.choice(np.arange(100,timestamps-100), size=12, replace=False)
  for t in incident_starting_times:
    d = np.random.randint(20, 50)
    event_type = np.random.choice(["congestion", "instability", "quality", "major"], p=[0.4, 0.4, 0.1, 0.1])
    if event_type == "congestion":
      queue_length[t:t+d] += np.linspace(4, 10, d)
    elif event_type == "instability":
      service_time[t:t+d] += np.random.normal(0, 1.0, d)
    elif event_type == "quality":
      defect_count[t:t+d] += np.random.randint(1, 4, d)
    elif event_type == "major":
      queue_length[t:t+d] += np.linspace(3, 8, d)
      service_time[t:t+d] += np.random.normal(0, 0.9, d)
      defect_count[t:t+d] += np.random.randint(1, 3, d)

  # Add many short degradation peroids
  n_events = 30
  incident_starting_times = np.random.choice(np.arange(50, timestamps - 50), size=n_events, replace=False)
  for t in incident_starting_times:
    # Issues can be caused by one of three reasons or by a major instability (all together)
    event_type = np.random.choice(["congestion", "instability", "quality", "major"], p=[0.35, 0.30, 0.25, 0.10])
    if event_type == "congestion":
        d = np.random.randint(10, 22)
        end = min(t + d, timestamps)
        d = end - t
        queue_length[t:end] += np.linspace(3, 8, d)
    elif event_type == "instability":
        d = np.random.randint(8, 18)
        end = min(t + d, timestamps)
        d = end - t
        service_time[t:end] += np.random.normal(0, 0.9, d)
    elif event_type == "quality":
        d = np.random.randint(8, 16)
        end = min(t + d, timestamps)
        d = end - t
        defect_count[t:end] += np.random.randint(1, 4 , d)
    elif event_type == "major":
        d = np.random.randint(15, 30)
        end = min(t + d, timestamps)
        d = end - t
        queue_length[t:end] += np.linspace(2, 6, d)
        service_time[t:end] += np.random.normal(0, 0.7, d)
        defect_count[t:end] += np.random.randint(1, 3, d)

  # Incident rule (when at least 2 out of 3 metrics indicate problems)
  # Rolling statistics
  queue_mean_20 = pd.Series(queue_length).rolling(20).mean()
  queue_std_20 = pd.Series(queue_length).rolling(20).std()
  service_std_20 = pd.Series(service_time).rolling(20).std()
  defect_spike = (defect_count >= 2).astype(int)
  recent_defect_spikes_10 = pd.Series(defect_spike).rolling(10).sum()

  # Check conditions
  congestion = queue_length > (queue_mean_20 + 0.8 * queue_std_20)
  instability = service_std_20 > 0.7
  low_quality = recent_defect_spikes_10 >= 1
  score = (congestion.astype(int)+instability.astype(int)+low_quality.astype(int))
  incident = (score >= 2).astype(int)

  #Build final dataframe
  df = pd.DataFrame({"time": t, "queue_length": queue_length, "service_time": service_time, "defect_count": defect_count, "incident": incident})
  # Remove NaNs from rolling
  df = df.dropna().reset_index(drop=True)
  return df
"""

def window_features(window_df):
  features = {}
  metric_cols = ["queue_length", "service_time", "defect_count"]
  for col in metric_cols:
    values = window_df[col].values
    features[f"{col}_last"] = values[-1]
    features[f"{col}_mean"] = values.mean()
    features[f"{col}_std"] = values.std()
    features[f"{col}_min"] = values.min()
    features[f"{col}_max"] = values.max()
    features[f"{col}_delta"] = values[-1] - values[0]
  return features

def build_dataset(df, W, H):
  X_rows = []
  y_rows = []
  for t in range(W-1, len(df)-H):
    past_window = df.iloc[(t-W+1):(t+1)]
    future_window = df["incident"].iloc[(t+1):(t+H+1)]
    features = window_features(past_window)
    label = int(future_window.max() > 0)
    X_rows.append(features)
    y_rows.append(label)
  X = pd.DataFrame(X_rows)
  y = np.array(y_rows)
  return X, y

# Split dataset into train, validation and test subsets
def split_by_time(X, y, train_ratio=0.7, val_ratio=0.15):
  n = len(X)
  train_end = int(n*train_ratio)
  val_end = int(n*(train_ratio + val_ratio))
  X_train = X.iloc[:train_end]
  X_val = X.iloc[train_end:val_end]
  X_test = X.iloc[val_end:]
  y_train = y[:train_end]
  y_val = y[train_end:val_end]
  y_test = y[val_end:]
  return X_train, y_train, X_val, y_val, X_test, y_test

def train_model(X_train, y_train, X_val, y_val, X_test, y_test):
  model = Pipeline([("scaler", StandardScaler()), ("classifier", LogisticRegression(class_weight="balanced", max_iter=1000))])
  model.fit(X_train, y_train)
  return model

def evaluate_model(model, X, y, thresholds = [0.3, 0.5, 0.7]):
  probabilities = model.predict_proba(X)[:, 1]
  pr_auc = average_precision_score(y, probabilities)
  best_result = None
  best_f1 = -1
  for threshold in thresholds:
    predictions = (probabilities >= threshold).astype(int)
    result = {"threshold": threshold, "precision": precision_score(y, predictions), "recall": recall_score(y, predictions), "f1": f1_score(y, predictions), "pr_auc": pr_auc}
    if result["f1"] > best_f1:
      best_f1 = result["f1"]
      best_result = result
  return best_result

def main():
  # 1) Generate synthetic data
  df = generate_data()
  # 2) Build supervised dataset
  W = 30
  H = 10
  X, y = build_dataset(df, W, H)
  # 3) Split by time into training, validation and test subsets
  X_train, y_train, X_val, y_val, X_test, y_test = split_by_time(X, y)
  # 4) Train and evaluate model
  model = train_model(X_train, y_train, X_val, y_val, X_test, y_test)
  results = evaluate_model(model, X_test, y_test)
  # 5) Print results
  print(f"Train shape: {X_train.shape}")
  print(f"Validation shape: {X_val.shape}")
  print(f"Test shape: {X_test.shape}")

  print("\nTest results:")
  print(f"Threshold : {results['threshold']:.2f}")
  print(f"Precision : {results['precision']:.3f}")
  print(f"Recall    : {results['recall']:.3f}")
  print(f"F1-score  : {results['f1']:.3f}")
  print(f"PR-AUC    : {results['pr_auc']:.3f}")
  return

main()

