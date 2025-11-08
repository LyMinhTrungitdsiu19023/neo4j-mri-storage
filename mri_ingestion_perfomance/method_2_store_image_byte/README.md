# MRI Data Ingestion into Neo4j with Image Byte Storage Method

This folder contains the implementation of storing MRI image data in Neo4j using binary storage method, where images are converted to base64-encoded bytes and stored directly in the database.

## Overview

This method converts MRI images (including DICOM files) to bytes and stores them directly in Neo4j nodes. The implementation includes comprehensive performance tracking and analysis.

## Files in this Directory

- `neo4j_mri_ingestion_multimedia.ipynb`: Main Jupyter notebook containing the ingestion code
- `performance_analysis.json`: Detailed performance metrics in JSON format
- `performance_analysis.png`: Visualization of performance metrics

## Prerequisites

The following Python packages are required:
- openpyxl
- pandas
- matplotlib
- neo4j
- tqdm
- pydicom
- PIL (Python Imaging Library)
- numpy

## Implementation Details

### Data Model
The implementation uses the following Neo4j data model:
- `Patient` nodes with unique IDs
- `ClinicalLibrary` nodes connected to patients
- `Sequence` nodes connected to libraries
- `Image` nodes containing the actual image data
- `Note` nodes containing clinical notes

### Process Flow
1. Clear existing database (optional)
2. Create schema and constraints
3. Load patient notes from Excel
4. Process MRI directory hierarchically
5. Convert images to bytes
6. Store data in Neo4j
7. Verify data loading
8. Generate performance analysis

## Performance Analysis

Based on the performance metrics, here are the key findings:

### Processing Summary
- Processed Patients: 515
- Total Libraries: 558
- Total Sequences: 3,761
- Total Images: 48,345
- Total Processing Time: 1,107.69 seconds (≈ 18.5 minutes)

### Image Processing Performance
The image conversion process shows:
- Average conversion time per image: ~0.01-0.02 seconds
- Maximum conversion time: Varies between 0.04-0.15 seconds for complex images
- Consistent performance across different image types

### Storage Analysis
The storage method demonstrates:
- Images are efficiently stored as base64-encoded bytes
- Handles both standard image formats and DICOM files
- Automatic conversion of DICOM pixel data to PNG format
- Built-in error handling for problematic files

### Neo4j Write Performance
Database write operations show:
- Consistent write times for node creation
- Efficient relationship establishment
- Handles large volumes of data effectively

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

## Advantages of this Method

1. **Direct Storage**: Images are stored directly in the database, eliminating the need for external file management
2. **Fast Retrieval**: No file system operations required for image access
3. **Data Integrity**: Images are guaranteed to be available with their metadata
4. **Transaction Support**: Full ACID compliance for image operations
5. **Efficient Binary Storage**: Base64 encoding provides reliable binary data storage

## Limitations

1. **Database Size**: Storing images directly increases the database size
2. **Memory Usage**: Large images may impact Neo4j memory usage
3. **Query Performance**: Large binary properties may affect query performance

## Performance Optimization Tips

1. Use appropriate Neo4j configuration for large binary properties
2. Consider implementing batch processing for large datasets
3. Monitor memory usage during bulk ingestion
4. Implement proper indexing strategies
5. Consider compression techniques for large images

## Error Handling

The implementation includes comprehensive error handling for:
- DICOM file processing
- Image conversion
- Database operations
- File system operations