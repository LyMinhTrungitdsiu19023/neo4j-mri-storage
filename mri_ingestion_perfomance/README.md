# MRI Data Storage Solutions in Neo4j

This repository contains two different implementations for storing MRI image data in Neo4j, each with its own advantages and trade-offs. Both methods were tested with the same dataset to provide a direct comparison.

## Dataset Overview

The dataset used for testing includes:
- 515 patients
- 558 clinical libraries
- 3,761 sequences
- 48,345 images
- 515 clinical notes

## Implementation Methods

### Method 1: File Path Storage
Located in: `method_1_store_image_path/`

This method stores file paths as references while keeping images in the file system.

### Method 2: Binary Storage
Located in: `method_2_store_image_byte/`

This method converts images to base64-encoded bytes and stores them directly in Neo4j.

## Performance Comparison

### Processing Time

| Metric | Method 1 (File Path) | Method 2 (Binary) |
|--------|---------------------|-------------------|
| Total Processing Time | 352.42 seconds (≈5.87 minutes) | 1,107.69 seconds (≈18.5 minutes) |
| Images per Second | 137.18 | 43.65 |
| Total Images Processed | 48,345 | 48,345 |

### Resource Usage

| Aspect | Method 1 (File Path) | Method 2 (Binary) |
|--------|---------------------|-------------------|
| Database Size | Minimal increase | Significant increase |
| Memory Usage | Lower | Higher |
| File System Usage | Original files maintained | No additional storage |

## Method Comparison

### Method 1: File Path Storage

#### Advantages
- Faster ingestion (3.14x faster than Method 2)
- Minimal database size impact
- Easier backup management
- Better query performance
- Lower memory requirements
- Maintains original file formats

#### Limitations
- Requires file system maintenance
- Potential for broken links
- Network access needed for remote files
- Separate backup needed for files

### Method 2: Binary Storage

#### Advantages
- Self-contained data storage
- No external dependencies
- Guaranteed data availability
- ACID compliance for images
- Simplified deployment
- Better for cloud/distributed systems

#### Limitations
- Slower ingestion
- Larger database size
- Higher memory usage
- Potentially slower queries
- More complex backup/restore

## Use Case Recommendations

### Choose Method 1 (File Path) when:
- Performance is a priority
- Storage space is limited
- Working with local systems
- Original files need to be accessed frequently
- Query performance is critical
- Multiple applications need file access

### Choose Method 2 (Binary) when:
- Data integrity is paramount
- System needs to be self-contained
- Cloud deployment is planned
- File system management is problematic
- Network file access is unreliable
- Simplified backup strategy is needed

## Common Features

Both implementations share:
- Same data model structure
- Similar error handling
- Comprehensive performance tracking
- Support for DICOM files
- Neo4j optimization capabilities
- Visualization support

## Technical Requirements

### Software Requirements
- Neo4j Database Server
- Python 3.x
- Jupyter Notebook

### Python Packages
- openpyxl
- pandas
- matplotlib
- neo4j
- tqdm
- pydicom
- PIL (Python Imaging Library)
- numpy

## Getting Started

1. Choose the appropriate method based on your requirements
2. Navigate to the respective directory
3. Follow the README instructions in that directory
4. Configure Neo4j connection details
5. Run the implementation notebook

## Performance Optimization

Both methods can be optimized through:
1. Proper indexing strategies
2. Batch processing implementation
3. Neo4j configuration tuning
4. Hardware optimization
5. Query optimization

## Conclusion

- Method 1 (File Path) is optimal for performance-critical, local deployments
- Method 2 (Binary) is better for distributed systems requiring self-contained data
- Choose based on your specific requirements for:
  - Performance
  - Storage
  - Data integrity
  - System architecture
  - Deployment environment