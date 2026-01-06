# AI Seating Planner

AI-driven seating arrangement optimizer that generates optimal seating plans based on constraints and preferences. Uses intelligent algorithms to maximize satisfaction and minimize conflicts.

## Features

- **Machine Learning-Based Clustering**: K-means algorithm for intelligent student grouping
- **Automated Exam Scheduling**: Multi-day exam scheduling across departments
- **Faculty Allocation**: Automatic assignment of invigilators per room
- **Constraint Satisfaction**: Ensures students from same batch/department are grouped intelligently
- **Scalable Design**: Handles thousands of students across multiple departments
- **CSV Export**: Generates comprehensive seating plan reports
- **One-Hot Encoding**: Proper categorical feature encoding for clustering

## Algorithm

### K-Means Clustering
The system uses K-means clustering to group students based on:
- **Batch Number**: Students' enrollment year
- **Department**: Academic department (CS, EE, AI, BBA)
- **One-Hot Encoding**: Converts categorical features into numerical format for clustering

### Workflow
1. **Data Loading**: Import student and teacher data from CSV files
2. **Feature Encoding**: Apply one-hot encoding to categorical features
3. **Clustering**: Group students into optimal clusters using K-means
4. **Room Assignment**: Allocate students to rooms based on room capacity
5. **Faculty Assignment**: Randomly assign qualified faculty to each room
6. **Schedule Generation**: Create day-wise exam schedule by department
7. **Export**: Save comprehensive seating plan to CSV

## Dataset Structure

### Students.csv
- **Columns**: `Batch`, `Dept`, `Name`, `ID`
- **Sample Size**: 2,706 students
- **Departments**: CS (704), EE (682), AI (660), BBA (660)
- **Batches**: 19, 20, 21, 22

### Teachers.csv
- **Columns**: `Dept`, `Name`
- **Sample Size**: 30 faculty members
- **Distribution**: Faculty across CS, EE, AI, and BBA departments

## Configuration

### Room Setup
```python
room_capacities = [35] * 25 + [30] * 5
# 25 rooms with 35 seats each
# 5 rooms with 30 seats each
# Total capacity: 1,025 seats
```

### Exam Schedule
```python
exam_schedule = {
    'Monday': 'CS',
    'Tuesday': 'EE',
    'Wednesday': 'AI',
    'Thursday': 'BBA'
}
```

## Requirements

```
pandas
scikit-learn
jupyter
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/shahbaz-awan/ai-seating-planner.git
cd ai-seating-planner
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Ensure you have the required data files:
   - `Students.csv` - Student database
   - `Teachers.csv` - Faculty database

## Usage

### Running in Jupyter Notebook

1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `Sitting PLan.ipynb`

3. Run all cells to generate the seating plan

4. The output will be saved to `exam_sitting_plan.csv`

### Output Format

The generated `exam_sitting_plan.csv` contains:
- **Room**: Assigned room number
- **Cluster**: K-means cluster assignment
- **Batch**: Student's batch number
- **Department**: Student's department
- **Exam Day**: Scheduled exam day
- **Student Name**: Student's full name
- **Student ID**: Unique student identifier
- **Faculty**: Assigned invigilator

## Example Output

```
Room     Cluster  Batch  Department  Exam Day   Student Name    Student ID  Faculty
Room 1   1        19     CS          Monday     John Smith      101         Alice Johnson
Room 1   1        19     CS          Monday     Alice Johnson   102         Alice Johnson
...
```

## Key Features Explained

### 1. Intelligent Clustering
- Groups students based on batch and department similarity
- Reduces conflicts by separating potentially related students
- Creates balanced clusters for fair distribution

### 2. Dynamic Room Allocation
- Automatically distributes students across available rooms
- Respects room capacity constraints
- Optimizes room utilization

### 3. Faculty Assignment
- Matches faculty to their departments
- Random selection ensures fair distribution of invigilation duties
- Each room gets a qualified invigilator

### 4. Multi-Day Scheduling
- Spreads exams across multiple days
- Department-based scheduling
- Prevents scheduling conflicts

## Technical Details

### Libraries Used
- **pandas**: Data manipulation and CSV handling
- **scikit-learn**: K-means clustering and one-hot encoding
- **jupyter**: Interactive development environment

### Algorithm Complexity
- **Time Complexity**: O(n * k * i) where n=students, k=clusters, i=iterations
- **Space Complexity**: O(n * f) where f=number of features after encoding

## Customization

### Modify Room Capacities
```python
room_capacities = [40] * 20 + [35] * 10  # Adjust as needed
```

### Change Number of Clusters
```python
kmeans = KMeans(n_clusters=5, n_init=10, random_state=42)
```

### Add More Exam Days
```python
exam_schedule = {
    'Monday': 'CS',
    'Tuesday': 'EE',
    'Wednesday': 'AI',
    'Thursday': 'BBA',
    'Friday': 'MATH'
}
```

## Project Structure

```
ai-seating-planner/
│
├── Sitting PLan.ipynb          # Main Jupyter notebook
├── Students.csv                # Student database (2,706 records)
├── Teachers.csv                # Faculty database (30 records)
├── exam_sitting_plan.csv       # Generated seating plan (output)
├── requirements.txt            # Python dependencies
└── README.md                   # This file
```

## Statistics

- **Total Students**: 2,706
- **Total Rooms**: 30
- **Total Faculty**: 30
- **Exam Days**: 4
- **Departments**: 4 (CS, EE, AI, BBA)
- **Batches**: 4 (19, 20, 21, 22)

## License

This project is open source and available for educational purposes.

## Author

Shahbaz Awan

## Future Enhancements

- Web-based interface for easy access
- Real-time seat availability tracking
- Student search functionality
- Conflict detection (same batch in same room)
- PDF export of seating arrangements
- Interactive visualization of room layouts
- Email notifications to students and faculty
