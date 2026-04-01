# ERD (Supabase Relational + PostGIS)

This data model is designed for San Pablo City operations, barangay-level context, coconut-first permaculture, and offline mobile sync.

## Mermaid ER Diagram

```mermaid
erDiagram
    AUTH_USERS ||--o{ FARMS : owns
    BARANGAYS ||--o{ FARMS : contains
    BARANGAYS ||--o{ SOIL_ZONES : scoped_to
    SOIL_ZONES ||--o{ FARMS : matched_by_location

    FARMS ||--o{ FARM_BOUNDARY_POINTS : has
    FARMS ||--o{ COCONUT_TREES : has
    FARMS ||--o{ AR_SESSIONS : records

    FARMS ||--o{ GUILD_RECOMMENDATIONS : receives
    GUILD_RECOMMENDATIONS ||--o{ GUILD_RECOMMENDATION_ITEMS : includes
    CROP_CATALOG ||--o{ GUILD_RECOMMENDATION_ITEMS : referenced_by

    GUILD_RECOMMENDATIONS ||--|| PLACEMENT_BLUEPRINTS : produces
    PLACEMENT_BLUEPRINTS ||--o{ PLACEMENT_CELLS : assigns
    CROP_CATALOG ||--o{ PLACEMENT_CELLS : placed_as

    MODEL_REGISTRY ||--o{ GUILD_RECOMMENDATIONS : versioned_by

    AUTH_USERS {
      uuid id PK
      string email
      timestamp created_at
    }

    BARANGAYS {
      uuid id PK
      string city_name
      string barangay_name
      string barangay_code
      geometry polygon_geom
      timestamp created_at
    }

    SOIL_ZONES {
      uuid id PK
      uuid barangay_id FK
      string zone_name
      geometry polygon_geom
      decimal ph
      jsonb npk
      string moisture_class
      string rainfall_class
      string elevation_class
      decimal organic_matter_pct
      string source_label
      timestamp created_at
      timestamp updated_at
    }

    FARMS {
      uuid id PK
      uuid user_id FK
      uuid barangay_id FK
      uuid soil_zone_id FK
      string farm_name
      geometry pin_point
      geometry boundary_polygon
      decimal area_sqm
      string status
      timestamp created_at
      timestamp updated_at
    }

    FARM_BOUNDARY_POINTS {
      uuid id PK
      uuid farm_id FK
      int point_order
      decimal lat
      decimal lng
      decimal ar_x
      decimal ar_y
      decimal ar_z
      timestamp captured_at
    }

    COCONUT_TREES {
      uuid id PK
      uuid farm_id FK
      string tree_label
      decimal lat
      decimal lng
      decimal ar_x
      decimal ar_y
      decimal ar_z
      decimal canopy_radius_m
      decimal height_m
      timestamp captured_at
    }

    AR_SESSIONS {
      uuid id PK
      uuid farm_id FK
      string device_model
      string ar_engine
      decimal compass_declination
      jsonb sun_path
      jsonb shade_zones
      decimal drift_score
      timestamp started_at
      timestamp ended_at
    }

    CROP_CATALOG {
      uuid id PK
      string crop_name
      string crop_role
      int maturity_days_min
      int maturity_days_max
      string light_requirement
      decimal spacing_m
      boolean active
      timestamp created_at
    }

    GUILD_RECOMMENDATIONS {
      uuid id PK
      uuid farm_id FK
      string guild_model_version
      string placement_model_version
      jsonb soil_snapshot
      jsonb feature_snapshot
      boolean applied_by_farmer
      timestamp generated_at
    }

    GUILD_RECOMMENDATION_ITEMS {
      uuid id PK
      uuid recommendation_id FK
      uuid crop_id FK
      string role_label
      decimal confidence
      jsonb xai_reasons
      boolean pass_60_90_rule
    }

    PLACEMENT_BLUEPRINTS {
      uuid id PK
      uuid recommendation_id FK
      jsonb constraints_snapshot
      jsonb output_summary
      timestamp generated_at
    }

    PLACEMENT_CELLS {
      uuid id PK
      uuid blueprint_id FK
      uuid crop_id FK
      int cell_row
      int cell_col
      decimal center_x_m
      decimal center_z_m
      decimal area_m2
      decimal expected_yield_kg
    }

    MODEL_REGISTRY {
      uuid id PK
      string model_name
      string model_type
      string model_version
      string onnx_uri
      string checksum
      timestamp released_at
    }
```

## Key Spatial Query

```sql
SELECT sz.*
FROM soil_zones sz
WHERE ST_Contains(sz.polygon_geom, ST_SetSRID(ST_Point(:lng, :lat), 4326))
LIMIT 1;
```

## Important Constraints

- Always enforce 60-90 day maturity window before final recommendation output.
- Coconut remains the anchor crop context for all guild generation.
- Every recommendation should keep soil and feature snapshots for reproducibility.
