# mug_shot

toward lazier inventory

## structure

pottery_inventory/
│
├── app.py
├── config.py
│
├── video/
│   ├── extract_frames.py
│   ├── detect_mugs.py
│   └── track_observations.py
│
├── vision/
│   ├── embeddings.py
│   ├── similarity.py
│   └── matching.py
│
├── inventory/
│   ├── database.py
│   ├── catalog.py
│   └── reconciliation.py
│
├── ui/
│   ├── capture.py
│   ├── inventory_view.py
│   └── review.py
│
├── models/
│
├── data/
│
└── tests/