# Page View Time Series Visualizer

A data visualization project analyzing freeCodeCamp forum page views from May 2016 to December 2019. The project uses Python, Pandas, Matplotlib, and Seaborn to create three visualizations: a line chart showing daily trends, a bar chart displaying average monthly page views by year, and box plots illustrating yearly and monthly distributions.

## Installation & Usage

Clone the repository and install dependencies:
```bash
git clone https://github.com/YOUR_USERNAME/page-view-time-series-visualizer.git
cd page-view-time-series-visualizer
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install pandas matplotlib seaborn
python main.py
```

## Project Structure

The main code is in `time_series_visualizer.py` with three functions: `draw_line_plot()`, `draw_bar_plot()`, and `draw_box_plot()`. Data is cleaned by removing the top and bottom 2.5% of outliers. All visualizations are saved as PNG files and unit tests can be run with `python main.py` or `pytest test_module.py`.