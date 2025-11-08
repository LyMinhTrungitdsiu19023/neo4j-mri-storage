# MRI Data Ingestion into Neo4j with File Path Storage Method

This folder contains the implementation of storing MRI image data in Neo4j using the file path storage method, where image file paths are stored as references in the database while the actual images remain in the file system.

## Overview

This method maintains MRI images in their original location on the file system and stores only the file paths in Neo4j nodes. The implementation includes comprehensive performance tracking and dataset analysis.

## Files in this Directory

- `neo4j_mri_ingestion.ipynb`: Main Jupyter notebook containing the ingestion code
- `neo4j_mri_analysis.ipynb`: Analysis notebook for examining the dataset structure
- `neo4j_mri_ingestion_performance.json`: Detailed performance metrics of the ingestion process
- `neo4j_dataset_analysis.json`: Statistical analysis of the dataset structure

## Dataset Analysis

Based on the dataset analysis, here are the key statistics:

### Node Distribution
- Total Patients: 515
- Total Clinical Libraries: 558
- Total Sequences: 3,761
- Total Images: 48,345
- Total Clinical Notes: 515

### Hierarchy Statistics
- Studies per Patient:
  - Average: 1.08
  - Minimum: 1
  - Maximum: 3
- Sequences per Study:
  - Average: 6.74
  - Minimum: 1
  - Maximum: 21
- Images per Sequence:
  - Average: 12.85
  - Minimum: 1
  - Maximum: 96

### Relationship Counts
- HAS_LIBRARY: 558
- HAS_SEQUENCE: 3,761
- HAS_IMAGE: 48,345
- HAS_NOTE: 515

## Performance Analysis

The ingestion process shows the following performance metrics:

### Processing Steps
1. Notes Collection:
   - Duration: 0.18 seconds
   - Processed: 515 notes

2. Notes Loading to Neo4j:
   - Duration: 8.70 seconds
   - Processed: 515 notes

3. MRI Data Loading to Neo4j:
   - Duration: 342.12 seconds
   - Images Processed: 48,345
   - Patients Processed: 515
   - Studies Processed: 558
   - Series Processed: 3,761

4. Verification Queries:
   - Duration: 1.42 seconds

### Overall Performance
- Total Processing Time: 352.42 seconds (≈ 5.87 minutes)
- Processing Rate:
  - 137.18 images per second
  - 1.46 patients per second
- Total Entities Processed:
  - 515 patients
  - 558 studies
  - 3,761 series
  - 48,345 images
  - 515 clinical notes

## Implementation Details

### Data Model
The implementation uses the following Neo4j data model:
- `Patient` nodes with unique IDs
- `ClinicalLibrary` nodes connected to patients
- `Sequence` nodes connected to libraries
- `Image` nodes containing file paths
- `Note` nodes containing clinical notes

### Process Flow
1. Load and process patient notes
2. Create schema and constraints
3. Process MRI directory structure
4. Store file paths in Neo4j
5. Create relationships
6. Verify data loading
7. Generate performance analysis

## Advantages of this Method

1. **Storage Efficiency**: 
   - Minimal database size increase
   - Images remain in original format
   - No data duplication

2. **Performance Benefits**:
   - Fast ingestion process
   - Efficient query performance
   - Lower memory usage

3. **Flexibility**:
   - Easy to update image files
   - Simple backup process
   - Maintains original file structure

4. **Integration**:
   - Works with existing file systems
   - Compatible with image viewing software
   - Easy to migrate

## Limitations

1. **File System Dependency**:
   - Requires maintaining file system structure
   - Potential for broken links if files move
   - Need for file system backups

2. **Access Control**:
   - Separate permissions needed for files
   - Additional security considerations
   - Network access required for remote files

## Usage

1. Ensure Neo4j is running and accessible
2. Configure connection details in the notebook:
   ```python
   URI = "neo4j://127.0.0.1:7687"
   USER = "neo4j"
   PASSWORD = "12345678"
   ```
3. Execute the Jupyter notebook cells sequentially

## Visualization

To visualize the data in Neo4j Browser, use this Cypher query:
```cypher
MATCH path = (p:Patient)-[:HAS_LIBRARY]->(l:ClinicalLibrary)
            -[:HAS_SEQUENCE]->(s:Sequence)-[:HAS_IMAGE]->(i:Image)
WHERE p.id = "2"  // Change to any patient ID
RETURN path LIMIT 25
```

## Performance Optimization Tips

1. Use batch processing for large datasets
2. Create proper indexes for frequently queried properties
3. Optimize file system layout for faster access
4. Use SSD storage for better file system performance
5. Implement proper caching strategies

## Error Handling

The implementation includes error handling for:
- File system operations
- Database operations
- Data validation
- Path resolution
- Relationship creation