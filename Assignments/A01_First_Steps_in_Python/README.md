[Copy_of_A04_Weather_Analyst.ipynb](https://github.com/user-attachments/files/35695364/Copy_of_A04_Weather_Analyst.ipynb)
{
  "cells": [
    {
      "cell_type": "markdown",
      "id": "158a324f",
      "metadata": {
        "id": "158a324f"
      },
      "source": [
        "# GDG on Campus CIC — Data Science Track\n",
        "## Practice Notebook + A04: NumPy & pandas I\n",
        "\n",
        "**Session 04: Weather Analyst** 🌦️\n",
        "**A04 deadline: Thursday, December 3, 2026, at 11:59 PM (Egypt time)**\n",
        "**Time:** about 75 minutes + 10 minutes for the GitHub upload + about 30 minutes of Codédex · **Points:** 10 (+0.5 bonus)\n",
        "\n",
        "### Instructions\n",
        "1. Save a copy of this notebook in Google Drive (**File › Save a copy in Drive**).\n",
        "2. Run the **setup cell** first. It loads four years of Seattle weather into a DataFrame called `w`.\n",
        "3. Complete the **10 warm-up exercises** and all **6 A04 tasks**.\n",
        "4. Run the **A04 check cell** after Task 6 and make sure it prints `All checks passed ✅`.\n",
        "5. Complete the one-day-change exercise at the end (bonus).\n",
        "6. Upload the finished notebook to your **track repository** on GitHub (steps at the end).\n",
        "7. Submit **two links** in Google Classroom: the Colab link (**Share › Anyone with the link — Viewer**) and your repository link.\n",
        "8. Complete **Codédex Git & GitHub — Chapter 1** (end of the notebook).\n",
        "\n",
        "> **The A04 rule: no loops.** Every task can be solved with one operation on a whole array or column. A `for` loop where a vectorized solution exists loses points. Use only concepts from Sessions 01–04."
      ]
    },
    {
      "cell_type": "markdown",
      "id": "1840252a",
      "metadata": {
        "id": "1840252a"
      },
      "source": [
        "## Setup — run this cell first\n",
        "\n",
        "The data is the same as in the session: **Seattle daily weather, 2012–2015** (vega-datasets collection, NOAA data). 1,461 rows, one per day:\n",
        "\n",
        "| Column | Meaning |\n",
        "|---|---|\n",
        "| `date` | the day, stored as text |\n",
        "| `precipitation` | rain or snow that day, in mm |\n",
        "| `temp_max`, `temp_min` | highest and lowest temperature, in °C |\n",
        "| `wind` | average wind speed, in m/s |\n",
        "| `weather` | a label: sun, fog, rain, drizzle or snow |\n",
        "\n",
        "If the link does not load, download `seattle-weather.csv` from Classroom, upload it in the **Files** panel (📁 on the left) and run the cell again."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 1,
      "id": "4bb85b07",
      "metadata": {
        "id": "4bb85b07",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 224
        },
        "outputId": "efd4ff46-3de8-49a7-87eb-e673a5669c4b"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "(1461, 6)\n"
          ]
        },
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "         date  precipitation  temp_max  temp_min  wind  weather\n",
              "0  2012/01/01            0.0      12.8       5.0   4.7  drizzle\n",
              "1  2012/01/02           10.9      10.6       2.8   4.5     rain\n",
              "2  2012/01/03            0.8      11.7       7.2   2.3     rain\n",
              "3  2012/01/04           20.3      12.2       5.6   4.7     rain\n",
              "4  2012/01/05            1.3       8.9       2.8   6.1     rain"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-0c027f4b-3d61-4328-b082-a592346bcaf6\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>date</th>\n",
              "      <th>precipitation</th>\n",
              "      <th>temp_max</th>\n",
              "      <th>temp_min</th>\n",
              "      <th>wind</th>\n",
              "      <th>weather</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>0</th>\n",
              "      <td>2012/01/01</td>\n",
              "      <td>0.0</td>\n",
              "      <td>12.8</td>\n",
              "      <td>5.0</td>\n",
              "      <td>4.7</td>\n",
              "      <td>drizzle</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>1</th>\n",
              "      <td>2012/01/02</td>\n",
              "      <td>10.9</td>\n",
              "      <td>10.6</td>\n",
              "      <td>2.8</td>\n",
              "      <td>4.5</td>\n",
              "      <td>rain</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>2</th>\n",
              "      <td>2012/01/03</td>\n",
              "      <td>0.8</td>\n",
              "      <td>11.7</td>\n",
              "      <td>7.2</td>\n",
              "      <td>2.3</td>\n",
              "      <td>rain</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>3</th>\n",
              "      <td>2012/01/04</td>\n",
              "      <td>20.3</td>\n",
              "      <td>12.2</td>\n",
              "      <td>5.6</td>\n",
              "      <td>4.7</td>\n",
              "      <td>rain</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>4</th>\n",
              "      <td>2012/01/05</td>\n",
              "      <td>1.3</td>\n",
              "      <td>8.9</td>\n",
              "      <td>2.8</td>\n",
              "      <td>6.1</td>\n",
              "      <td>rain</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-0c027f4b-3d61-4328-b082-a592346bcaf6')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-0c027f4b-3d61-4328-b082-a592346bcaf6 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-0c027f4b-3d61-4328-b082-a592346bcaf6');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "variable_name": "w",
              "summary": "{\n  \"name\": \"w\",\n  \"rows\": 1461,\n  \"fields\": [\n    {\n      \"column\": \"date\",\n      \"properties\": {\n        \"dtype\": \"object\",\n        \"num_unique_values\": 1461,\n        \"samples\": [\n          \"2014/06/11\",\n          \"2015/01/10\",\n          \"2013/02/17\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"precipitation\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 6.680194322314731,\n        \"min\": 0.0,\n        \"max\": 55.9,\n        \"num_unique_values\": 111,\n        \"samples\": [\n          43.4,\n          8.1,\n          1.3\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"temp_max\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 7.349758097360185,\n        \"min\": -1.6,\n        \"max\": 35.6,\n        \"num_unique_values\": 67,\n        \"samples\": [\n          25.6,\n          8.3,\n          8.9\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"temp_min\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 5.023004179961267,\n        \"min\": -7.1,\n        \"max\": 18.3,\n        \"num_unique_values\": 55,\n        \"samples\": [\n          13.3,\n          0.6,\n          14.4\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"wind\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 1.4378250588746244,\n        \"min\": 0.4,\n        \"max\": 9.5,\n        \"num_unique_values\": 79,\n        \"samples\": [\n          8.1,\n          4.7,\n          2.6\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"weather\",\n      \"properties\": {\n        \"dtype\": \"category\",\n        \"num_unique_values\": 5,\n        \"samples\": [\n          \"rain\",\n          \"fog\",\n          \"sun\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    }\n  ]\n}"
            }
          },
          "metadata": {},
          "execution_count": 1
        }
      ],
      "source": [
        "# Setup cell — do not change it.\n",
        "import numpy as np\n",
        "import pandas as pd\n",
        "\n",
        "URL = \"https://cdn.jsdelivr.net/npm/vega-datasets@1/data/seattle-weather.csv\"\n",
        "try:\n",
        "    w = pd.read_csv(URL)\n",
        "except Exception:\n",
        "    w = pd.read_csv(\"seattle-weather.csv\")   # fallback: the file from Classroom\n",
        "\n",
        "print(w.shape)\n",
        "w.head()"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "c32c7dc0",
      "metadata": {
        "id": "c32c7dc0"
      },
      "source": [
        "## Warm-up · Part 1: one line instead of a loop (5 exercises)\n",
        "\n",
        "The cell below takes the **365 daily maximum temperatures of 2013** as a NumPy array called `t13` — the same idea as `temps` for 2012 in the session.\n",
        "\n",
        "Each exercise shows an **S02-style loop**. Run it to see the answer, then write **one NumPy line** that gives the same answer."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 2,
      "id": "a0b29cd4",
      "metadata": {
        "id": "a0b29cd4",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "161db183-edb4-4ddd-9566-107f36213082"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "(365,) float64\n",
            "[ 5.   6.1  6.7 10.   6.7]\n"
          ]
        }
      ],
      "source": [
        "t13 = w.loc[w[\"date\"].str.startswith(\"2013\"), \"temp_max\"].to_numpy()\n",
        "print(t13.shape, t13.dtype)\n",
        "print(t13[:5])"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "f407b1e2",
      "metadata": {
        "id": "f407b1e2"
      },
      "source": [
        "### Exercise 1 — Count with a mask\n",
        "\n",
        "Count the days in 2013 with a maximum temperature **above 25 °C**.\n",
        "\n",
        "**Expected result:** `60` from both lines."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 4,
      "id": "29e164cf",
      "metadata": {
        "id": "29e164cf",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "2f3faa1c-5c3c-46fe-9a89-3345a8e8c896"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "60\n",
            "60\n"
          ]
        }
      ],
      "source": [
        "# Loop version (S02 style)\n",
        "count = 0\n",
        "for t in t13:\n",
        "    if t > 25:\n",
        "        count += 1\n",
        "print(count)\n",
        "\n",
        "mask = t13>25\n",
        "print(mask.sum())"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "91b2d57c",
      "metadata": {
        "id": "91b2d57c"
      },
      "source": [
        "### Exercise 2 — The average\n",
        "\n",
        "Compute the average maximum temperature of 2013, rounded to 2 decimals.\n",
        "\n",
        "**Expected result:** `16.06` from both lines."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 7,
      "id": "06d17fba",
      "metadata": {
        "id": "06d17fba",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "3888272d-d8c3-4a59-f5be-b854a18cb650"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "16.06\n",
            "16.06\n"
          ]
        }
      ],
      "source": [
        "# Loop version\n",
        "total = 0\n",
        "for t in t13:\n",
        "    total += t\n",
        "print(round(total / len(t13), 2))\n",
        "\n",
        "print(round(t13.mean(), 2))"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "d5eb1b9d",
      "metadata": {
        "id": "d5eb1b9d"
      },
      "source": [
        "### Exercise 3 — Arithmetic on every value\n",
        "\n",
        "Convert every temperature to Fahrenheit (`°F = °C × 9 / 5 + 32`). Print the first three values, rounded to 1 decimal.\n",
        "\n",
        "**Expected result:** `[41.0, 43.0, 44.1]` from the loop and `[41.  43.  44.1]` from NumPy (same numbers, NumPy prints them differently)."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 8,
      "id": "8a26273b",
      "metadata": {
        "id": "8a26273b",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "c0b70f64-ba6d-4193-f9e5-59a86dce75c2"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "[41.0, 43.0, 44.1]\n",
            "[41.  43.  44.1 50.  44.1 45.  50.  53.1 50.  37.9 37.  37.  36.  37.9\n",
            " 44.1 43.  39.  37.9 34.  37.9 36.  37.9 45.  45.  51.1 46.9 42.1 43.\n",
            " 46.9 48.  48.9 53.1 43.  48.  51.1 50.  51.1 48.9 46.  46.9 48.  46.9\n",
            " 52.  48.9 48.9 55.9 52.  48.9 46.  51.1 46.  44.1 46.  50.  48.  51.1\n",
            " 48.  50.  53.1 59.  57.  52.  55.9 48.9 45.  54.  53.1 55.  46.  51.1\n",
            " 55.  53.1 53.1 57.9 51.1 48.  53.1 55.  52.  50.  48.9 50.  54.  62.1\n",
            " 62.1 55.9 61.  64.9 68.  69.1 63.  57.  62.1 57.9 57.  54.  46.9 55.9\n",
            " 54.  59.  54.  46.  51.1 55.  57.  57.  59.  53.1 55.9 57.  54.  61.\n",
            " 64.  70.  71.1 69.1 57.  59.  57.  55.  64.9 69.1 71.1 77.  84.  87.1\n",
            " 69.1 66.9 73.  79.  81.  71.1 66.  64.9 63.  71.1 63.  62.1 64.9 66.9\n",
            " 60.1 52.  54.  62.1 64.  64.9 62.1 63.  61.  62.1 66.9 73.  69.1 72.\n",
            " 79.  80.1 80.1 71.1 69.1 69.1 71.1 68.  69.1 70.  68.  78.1 75.  78.1\n",
            " 73.9 68.  63.  69.1 78.1 72.  70.  73.9 72.  70.  87.1 86.  93.  89.1\n",
            " 82.9 79.  71.1 73.9 79.  75.  80.1 86.  72.  73.  66.9 79.  82.  82.\n",
            " 88.  72.  79.  82.  77.  75.  79.  88.  88.  88.  88.  78.1 70.  77.\n",
            " 77.  71.1 69.1 63.  77.  84.  86.  87.1 88.  82.9 82.9 78.1 77.  78.1\n",
            " 82.  81.  70.  84.  78.1 79.  80.1 78.1 82.  84.  77.  77.  72.  75.9\n",
            " 80.1 80.1 75.  79.  82.  82.  82.  77.  73.  68.  71.1 73.9 80.1 79.\n",
            " 80.1 93.  78.1 66.  71.1 66.  71.1 64.  70.  78.1 73.9 70.  63.  61.\n",
            " 64.  61.  63.  57.  62.1 57.9 57.  57.9 55.  57.9 64.  68.  73.  61.\n",
            " 57.  59.  57.9 57.  57.9 59.  60.1 60.1 55.  57.9 55.  51.1 51.1 53.1\n",
            " 57.9 55.  50.  54.  53.1 57.  57.9 55.9 59.  57.9 64.  57.9 54.  51.1\n",
            " 55.9 55.  52.  55.9 52.  52.  61.  60.1 57.  52.  51.1 50.  53.1 55.\n",
            " 55.9 46.  46.  48.9 52.  53.1 54.  54.  57.9 53.1 48.9 52.  55.9 46.\n",
            " 41.  39.9 34.  34.  32.  36.  34.  42.1 41.  42.1 48.9 48.9 53.1 50.\n",
            " 46.9 46.  41.  46.9 48.  51.1 53.1 46.9 44.1 44.1 48.  48.9 45.  48.\n",
            " 46.9]\n"
          ]
        }
      ],
      "source": [
        "# Loop version\n",
        "fahrenheit = []\n",
        "for t in t13:\n",
        "    fahrenheit.append(t * 9 / 5 + 32)\n",
        "print([round(float(f), 1) for f in fahrenheit[:3]])\n",
        "\n",
        "print(np.round(t13 * 9 / 5 + 32, 1))"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "0f41a0ee",
      "metadata": {
        "id": "0f41a0ee"
      },
      "source": [
        "### Exercise 4 — The hottest day and where it is\n",
        "\n",
        "Find the highest temperature **and its position** (index) in the array. Use `.max()` and `.argmax()`.\n",
        "\n",
        "**Expected result:** `33.9 180` from both. Index 180 is 30 June 2013 — counting starts at 0."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 9,
      "id": "b0c782c2",
      "metadata": {
        "id": "b0c782c2",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "e795b454-e2eb-4249-af0f-5cece07f53ee"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "33.9 180\n",
            "33.9 180\n"
          ]
        }
      ],
      "source": [
        "# Loop version\n",
        "best, best_i = t13[0], 0\n",
        "for i in range(len(t13)):\n",
        "    if t13[i] > best:\n",
        "        best, best_i = t13[i], i\n",
        "print(best, best_i)\n",
        "\n",
        "print(np.max(t13),np.argmax(t13))"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "7eedd4af",
      "metadata": {
        "id": "7eedd4af"
      },
      "source": [
        "### Exercise 5 — Filter with a mask\n",
        "\n",
        "Make a mask `cold` for the days of 2013 **below 5 °C**. Print how many there are, then print the cold temperatures themselves with `t13[cold]`.\n",
        "\n",
        "**Expected result:** `17`, then an array of 17 temperatures, all below 5."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 10,
      "id": "15f337ed",
      "metadata": {
        "id": "15f337ed",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "2e8c7ef5-96c2-4160-89f1-ab5b254edcb8"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "17\n"
          ]
        }
      ],
      "source": [
        "mask = t13<5\n",
        "print(mask.sum())"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "38a60b14",
      "metadata": {
        "id": "38a60b14"
      },
      "source": [
        "## Warm-up · Part 2: Question Race (5 exercises)\n",
        "\n",
        "Now the whole table. Use `w` from the setup cell. Start each exercise from the **question**, then choose the pandas tool that answers it."
      ]
    },
    {
      "cell_type": "markdown",
      "id": "6a181c1e",
      "metadata": {
        "id": "6a181c1e"
      },
      "source": [
        "### Exercise 6 — The first-look checklist\n",
        "\n",
        "Run the five first-look steps on `w`: `shape`, `head()`, `info()`, `describe()`, and `value_counts()` on the `weather` column. Put each in its own line (use `print()` or `display()` for all but the last).\n",
        "\n",
        "**Expected result:** `(1461, 6)`; no missing values; `sun 714 · fog 411 · rain 259 · drizzle 54 · snow 23`."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 12,
      "id": "0c23d080",
      "metadata": {
        "id": "0c23d080",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 498
        },
        "outputId": "93d15208-0718-4634-f857-aba563fad9c0"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "<class 'pandas.core.frame.DataFrame'>\n",
            "RangeIndex: 1461 entries, 0 to 1460\n",
            "Data columns (total 6 columns):\n",
            " #   Column         Non-Null Count  Dtype  \n",
            "---  ------         --------------  -----  \n",
            " 0   date           1461 non-null   object \n",
            " 1   precipitation  1461 non-null   float64\n",
            " 2   temp_max       1461 non-null   float64\n",
            " 3   temp_min       1461 non-null   float64\n",
            " 4   wind           1461 non-null   float64\n",
            " 5   weather        1461 non-null   object \n",
            "dtypes: float64(4), object(2)\n",
            "memory usage: 68.6+ KB\n"
          ]
        },
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "weather\n",
              "sun        714\n",
              "fog        411\n",
              "rain       259\n",
              "drizzle     54\n",
              "snow        23\n",
              "Name: count, dtype: int64"
            ],
            "text/html": [
              "<div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>count</th>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>weather</th>\n",
              "      <th></th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>sun</th>\n",
              "      <td>714</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>fog</th>\n",
              "      <td>411</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>rain</th>\n",
              "      <td>259</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>drizzle</th>\n",
              "      <td>54</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>snow</th>\n",
              "      <td>23</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div><br><label><b>dtype:</b> int64</label>"
            ]
          },
          "metadata": {},
          "execution_count": 12
        }
      ],
      "source": [
        "np.shape(w)\n",
        "np.shape(w.head())\n",
        "w.info()\n",
        "w.describe()\n",
        "w[\"weather\"].value_counts()"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "0953a8d4",
      "metadata": {
        "id": "0953a8d4"
      },
      "source": [
        "### Exercise 7 — Selecting with `loc` and `iloc`\n",
        "\n",
        "1. Use `loc` to show rows `0` to `2` and only the columns `date` and `temp_max`.\n",
        "2. Use `iloc` to show the first three rows and the first three columns.\n",
        "\n",
        "**Expected result:** two small tables, each with 3 rows. Notice that `loc[0:2]` **includes** row 2, while `iloc[:3]` stops **before** position 3."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 15,
      "id": "2e6d90bf",
      "metadata": {
        "id": "2e6d90bf",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 143
        },
        "outputId": "e78b4ff4-e0dd-42c0-dbd1-3c9b22226eec"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "         date  precipitation  temp_max\n",
              "0  2012/01/01            0.0      12.8\n",
              "1  2012/01/02           10.9      10.6\n",
              "2  2012/01/03            0.8      11.7"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-7855905d-d872-468b-9cdf-b880d720aa23\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>date</th>\n",
              "      <th>precipitation</th>\n",
              "      <th>temp_max</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>0</th>\n",
              "      <td>2012/01/01</td>\n",
              "      <td>0.0</td>\n",
              "      <td>12.8</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>1</th>\n",
              "      <td>2012/01/02</td>\n",
              "      <td>10.9</td>\n",
              "      <td>10.6</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>2</th>\n",
              "      <td>2012/01/03</td>\n",
              "      <td>0.8</td>\n",
              "      <td>11.7</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-7855905d-d872-468b-9cdf-b880d720aa23')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-7855905d-d872-468b-9cdf-b880d720aa23 button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-7855905d-d872-468b-9cdf-b880d720aa23');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "summary": "{\n  \"name\": \"w\",\n  \"rows\": 3,\n  \"fields\": [\n    {\n      \"column\": \"date\",\n      \"properties\": {\n        \"dtype\": \"object\",\n        \"num_unique_values\": 3,\n        \"samples\": [\n          \"2012/01/01\",\n          \"2012/01/02\",\n          \"2012/01/03\"\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"precipitation\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 6.075360071633615,\n        \"min\": 0.0,\n        \"max\": 10.9,\n        \"num_unique_values\": 3,\n        \"samples\": [\n          0.0,\n          10.9,\n          0.8\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    },\n    {\n      \"column\": \"temp_max\",\n      \"properties\": {\n        \"dtype\": \"number\",\n        \"std\": 1.1000000000000005,\n        \"min\": 10.6,\n        \"max\": 12.8,\n        \"num_unique_values\": 3,\n        \"samples\": [\n          12.8,\n          10.6,\n          11.7\n        ],\n        \"semantic_type\": \"\",\n        \"description\": \"\"\n      }\n    }\n  ]\n}"
            }
          },
          "metadata": {},
          "execution_count": 15
        }
      ],
      "source": [
        "w.loc[0:2,[\"date\",\"temp_max\"]]\n",
        "w.iloc[:3,:3]"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "44ece73a",
      "metadata": {
        "id": "44ece73a"
      },
      "source": [
        "### Exercise 8 — Filtering with `&` and `|`\n",
        "\n",
        "1. How many days were labelled `snow` **and** had a maximum temperature above 5 °C?\n",
        "2. How many days had more than 20 mm of precipitation **or** wind above 7 m/s?\n",
        "\n",
        "Remember: `&` and `|`, with brackets around each condition.\n",
        "\n",
        "**Expected result:** `12`, then `70`."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": null,
      "id": "6e48e822",
      "metadata": {
        "id": "6e48e822"
      },
      "outputs": [],
      "source": [
        "w.loc[(w[\"weather\"]==\"snow\") & (w[\"temp_max\"]>5),\"weather\"].count()\n",
        "w.loc[(w[\"precipitation\"]>20) | (w[\"wind\"]>7),\"precipitation\"].count()"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "70fad623",
      "metadata": {
        "id": "70fad623"
      },
      "source": [
        "### Exercise 9 — Sorting\n",
        "\n",
        "Show the **windiest day** in the data: sort by `wind` from largest to smallest and keep the first row. Show only `date`, `wind` and `weather`.\n",
        "\n",
        "**Expected result:** `2012/12/17`, wind `9.5`, labelled `rain`."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 16,
      "id": "05fcbe09",
      "metadata": {
        "id": "05fcbe09",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 81
        },
        "outputId": "8c93cd00-1b82-4ee3-dd58-5307dbf15fbd"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "           date  wind weather\n",
              "351  2012/12/17   9.5    rain"
            ],
            "text/html": [
              "\n",
              "  <div id=\"df-6b04c8a5-815a-4dda-a9a6-1bc7ab32e90f\" class=\"colab-df-container\">\n",
              "    <div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>date</th>\n",
              "      <th>wind</th>\n",
              "      <th>weather</th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>351</th>\n",
              "      <td>2012/12/17</td>\n",
              "      <td>9.5</td>\n",
              "      <td>rain</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div>\n",
              "    <div class=\"colab-df-buttons\">\n",
              "\n",
              "  <div class=\"colab-df-container\">\n",
              "    <button class=\"colab-df-convert\" onclick=\"convertToInteractive('df-6b04c8a5-815a-4dda-a9a6-1bc7ab32e90f')\"\n",
              "            title=\"Convert this dataframe to an interactive table.\"\n",
              "            style=\"display:none;\">\n",
              "\n",
              "  <svg xmlns=\"http://www.w3.org/2000/svg\" height=\"24px\" viewBox=\"0 -960 960 960\">\n",
              "    <path d=\"M120-120v-720h720v720H120Zm60-500h600v-160H180v160Zm220 220h160v-160H400v160Zm0 220h160v-160H400v160ZM180-400h160v-160H180v160Zm440 0h160v-160H620v160ZM180-180h160v-160H180v160Zm440 0h160v-160H620v160Z\"/>\n",
              "  </svg>\n",
              "    </button>\n",
              "\n",
              "  <style>\n",
              "    .colab-df-container {\n",
              "      display:flex;\n",
              "      gap: 12px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert {\n",
              "      background-color: #E8F0FE;\n",
              "      border: none;\n",
              "      border-radius: 50%;\n",
              "      cursor: pointer;\n",
              "      display: none;\n",
              "      fill: #1967D2;\n",
              "      height: 32px;\n",
              "      padding: 0 0 0 0;\n",
              "      width: 32px;\n",
              "    }\n",
              "\n",
              "    .colab-df-convert:hover {\n",
              "      background-color: #E2EBFA;\n",
              "      box-shadow: 0px 1px 2px rgba(60, 64, 67, 0.3), 0px 1px 3px 1px rgba(60, 64, 67, 0.15);\n",
              "      fill: #174EA6;\n",
              "    }\n",
              "\n",
              "    .colab-df-buttons div {\n",
              "      margin-bottom: 4px;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert {\n",
              "      background-color: #3B4455;\n",
              "      fill: #D2E3FC;\n",
              "    }\n",
              "\n",
              "    [theme=dark] .colab-df-convert:hover {\n",
              "      background-color: #434B5C;\n",
              "      box-shadow: 0px 1px 3px 1px rgba(0, 0, 0, 0.15);\n",
              "      filter: drop-shadow(0px 1px 2px rgba(0, 0, 0, 0.3));\n",
              "      fill: #FFFFFF;\n",
              "    }\n",
              "  </style>\n",
              "\n",
              "    <script>\n",
              "      const buttonEl =\n",
              "        document.querySelector('#df-6b04c8a5-815a-4dda-a9a6-1bc7ab32e90f button.colab-df-convert');\n",
              "      buttonEl.style.display =\n",
              "        google.colab.kernel.accessAllowed ? 'block' : 'none';\n",
              "\n",
              "      async function convertToInteractive(key) {\n",
              "        const element = document.querySelector('#df-6b04c8a5-815a-4dda-a9a6-1bc7ab32e90f');\n",
              "        const dataTable =\n",
              "          await google.colab.kernel.invokeFunction('convertToInteractive',\n",
              "                                                    [key], {});\n",
              "        if (!dataTable) return;\n",
              "\n",
              "        const docLinkHtml = 'Like what you see? Visit the ' +\n",
              "          '<a target=\"_blank\" href=https://colab.research.google.com/notebooks/data_table.ipynb>data table notebook</a>'\n",
              "          + ' to learn more about interactive tables.';\n",
              "        element.innerHTML = '';\n",
              "        dataTable['output_type'] = 'display_data';\n",
              "        await google.colab.output.renderOutput(dataTable, element);\n",
              "        const docLink = document.createElement('div');\n",
              "        docLink.innerHTML = docLinkHtml;\n",
              "        element.appendChild(docLink);\n",
              "      }\n",
              "    </script>\n",
              "  </div>\n",
              "\n",
              "\n",
              "    </div>\n",
              "  </div>\n"
            ],
            "application/vnd.google.colaboratory.intrinsic+json": {
              "type": "dataframe",
              "repr_error": "0"
            }
          },
          "metadata": {},
          "execution_count": 16
        }
      ],
      "source": [
        "w.loc[:,[\"date\",\"wind\",\"weather\"]].sort_values(by=\"wind\",ascending=False).head(1)"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "06de1a9e",
      "metadata": {
        "id": "06de1a9e"
      },
      "source": [
        "### Exercise 10 — groupby\n",
        "\n",
        "What is the **average precipitation** for each weather label? Round to 2 decimals and sort from smallest to largest.\n",
        "\n",
        "**Expected result:** `drizzle 0.02 · sun 0.34 · rain 5.10 · fog 6.46 · snow 9.05`. Does it surprise you that `fog` days are wetter than `rain` days? Labels can be wrong — remember slide 23."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 19,
      "id": "f40eee0e",
      "metadata": {
        "id": "f40eee0e",
        "colab": {
          "base_uri": "https://localhost:8080/",
          "height": 272
        },
        "outputId": "d44d4495-f9a4-4d4f-f0f5-de11fcf6ce06"
      },
      "outputs": [
        {
          "output_type": "execute_result",
          "data": {
            "text/plain": [
              "weather\n",
              "drizzle    0.02\n",
              "sun        0.34\n",
              "rain       5.10\n",
              "fog        6.46\n",
              "snow       9.05\n",
              "Name: precipitation, dtype: float64"
            ],
            "text/html": [
              "<div>\n",
              "<style scoped>\n",
              "    .dataframe tbody tr th:only-of-type {\n",
              "        vertical-align: middle;\n",
              "    }\n",
              "\n",
              "    .dataframe tbody tr th {\n",
              "        vertical-align: top;\n",
              "    }\n",
              "\n",
              "    .dataframe thead th {\n",
              "        text-align: right;\n",
              "    }\n",
              "</style>\n",
              "<table border=\"1\" class=\"dataframe\">\n",
              "  <thead>\n",
              "    <tr style=\"text-align: right;\">\n",
              "      <th></th>\n",
              "      <th>precipitation</th>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>weather</th>\n",
              "      <th></th>\n",
              "    </tr>\n",
              "  </thead>\n",
              "  <tbody>\n",
              "    <tr>\n",
              "      <th>drizzle</th>\n",
              "      <td>0.02</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>sun</th>\n",
              "      <td>0.34</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>rain</th>\n",
              "      <td>5.10</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>fog</th>\n",
              "      <td>6.46</td>\n",
              "    </tr>\n",
              "    <tr>\n",
              "      <th>snow</th>\n",
              "      <td>9.05</td>\n",
              "    </tr>\n",
              "  </tbody>\n",
              "</table>\n",
              "</div><br><label><b>dtype:</b> float64</label>"
            ]
          },
          "metadata": {},
          "execution_count": 19
        }
      ],
      "source": [
        "w.groupby(\"weather\")[\"precipitation\"].mean().round(2).sort_values()"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "c56be581",
      "metadata": {
        "id": "c56be581"
      },
      "source": [
        "## A04 — Weather Analyst 🌦️\n",
        "\n",
        "A local news site wants a short weather summary of Seattle: how hot 2015 was, its hottest week, how the months compare, and five quick facts for readers.\n",
        "\n",
        "Complete the six tasks **in order**: later tasks use the columns and arrays you create in earlier ones.\n",
        "\n",
        "* **No loops** — use masks, vectorized operations, aggregations and `groupby`.\n",
        "* Print exactly what each task asks, so you can compare with the **Expected result**.\n",
        "* Keep the setup cell unchanged."
      ]
    },
    {
      "cell_type": "markdown",
      "id": "3e04cafe",
      "metadata": {
        "id": "3e04cafe"
      },
      "source": [
        "### Task 1 — Real dates, year and month\n",
        "\n",
        "The `date` column is text. Make it useful:\n",
        "\n",
        "1. Convert `date` to real dates with `pd.to_datetime`.\n",
        "2. Add a column `year` with `w[\"date\"].dt.year` and a column `month` with `w[\"date\"].dt.month`.\n",
        "3. Print the shape of `w` and the number of different weather labels with `nunique()`.\n",
        "\n",
        "**Expected result**\n",
        "\n",
        "```\n",
        "(1461, 8)\n",
        "5\n",
        "```"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 20,
      "id": "3fbba535",
      "metadata": {
        "id": "3fbba535",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "7cac7916-57f7-40d6-aba6-3bf22234351f"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "(1461, 8)\n",
            "5\n"
          ]
        }
      ],
      "source": [
        "w[\"date\"] = pd.to_datetime(w[\"date\"])\n",
        "w[\"year\"] = w[\"date\"].dt.year\n",
        "w[\"month\"] = w[\"date\"].dt.month\n",
        "print(w.shape)\n",
        "print(w[\"weather\"].nunique())"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "c73a5455",
      "metadata": {
        "id": "c73a5455"
      },
      "source": [
        "### Task 2 — 2015 as an array: hot days\n",
        "\n",
        "1. Select the `temp_max` values of **2015** with a mask on `year`, and turn them into a NumPy array called `t15` with `.to_numpy()`.\n",
        "2. Print its shape, its mean (2 decimals), its minimum and its maximum on one line.\n",
        "3. Make a mask `hot15` for days **above 25 °C**. Print the number of hot days and the **percentage** of hot days in 2015 (1 decimal).\n",
        "\n",
        "*Hint:* the mean of a True/False array is the share of `True` values.\n",
        "\n",
        "**Expected result**\n",
        "\n",
        "```\n",
        "(365,) 17.43 1.7 35.0\n",
        "Hot days: 65\n",
        "Share of hot days: 17.8 %\n",
        "```"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 38,
      "id": "3875f6e1",
      "metadata": {
        "id": "3875f6e1",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "0607a539-8955-47c3-d1f5-b864ad161df9"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "(365,) 17.43 1.7 35.0\n",
            "Hot days: 65\n",
            "Share of hot days: 17.8 %\n"
          ]
        }
      ],
      "source": [
        "mask = w[\"year\"] == 2015\n",
        "t15 = w.loc[mask, \"temp_max\"].to_numpy()\n",
        "print(t15.shape, t15.mean().round(2), t15.min(), t15.max())\n",
        "\n",
        "hot15 = t15 > 25\n",
        "print(\"Hot days:\", hot15.sum())\n",
        "print(\"Share of hot days:\", round(hot15.mean() * 100, 1), \"%\")"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "4c3af38d",
      "metadata": {
        "id": "4c3af38d"
      },
      "source": [
        "### Task 3 — Normalized temperatures\n",
        "\n",
        "Temperatures on different scales are hard to compare. Two common ways to put them on a standard scale:\n",
        "\n",
        "* **z-score:** `z = (t15 - mean) / std` — how many standard deviations above or below the average a day is.\n",
        "* **min–max scaling:** `scaled = (t15 - min) / (max - min)` — puts every value between 0 and 1.\n",
        "\n",
        "1. Create `z15` and `scaled15` with **one line each** (no loops).\n",
        "2. Print the mean and standard deviation of `z15`, rounded to 2 decimals.\n",
        "3. Print the minimum and maximum of `scaled15`.\n",
        "4. Count the days with `z15 > 2` — unusually hot days, more than two standard deviations above the 2015 average.\n",
        "\n",
        "*Note:* `-0.0` and `0.0` are the same number.\n",
        "\n",
        "**Expected result**\n",
        "\n",
        "```\n",
        "0.0 1.0\n",
        "0.0 1.0\n",
        "Unusually hot days: 12\n",
        "```"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 42,
      "id": "5873d157",
      "metadata": {
        "id": "5873d157",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "21261c74-6755-4eac-b078-224aebd64bd3"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "-0.0 1.0\n",
            "0.0 1.0\n",
            "Unusually hot days: 12\n"
          ]
        }
      ],
      "source": [
        "z15 = (t15 - t15.mean()) / t15.std()\n",
        "scaled15 = (t15 - t15.min()) / (t15.max() - t15.min())\n",
        "print(z15.mean().round(2), z15.std().round(2))\n",
        "print(scaled15.min(), scaled15.max())\n",
        "print(\"Unusually hot days:\", (z15 > 2).sum())"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "994310d8",
      "metadata": {
        "id": "994310d8"
      },
      "source": [
        "### Task 4 — The hottest week of 2015\n",
        "\n",
        "Use the 2D idea from slide 15:\n",
        "\n",
        "1. Take the first **364** values of `t15` (52 × 7 days) and `reshape` them into **52 rows of 7**.\n",
        "2. Compute the 52 weekly averages with `mean(axis=1)` and store them in `weekly15`.\n",
        "3. Find the hottest week with `argmax()`, and print its number (index) and its average (1 decimal).\n",
        "4. Print the **date the hottest week starts**. The dates of 2015 are in `w.loc[w[\"year\"] == 2015, \"date\"]`; week `i` starts at position `i * 7` (use `.iloc`).\n",
        "\n",
        "**Expected result**\n",
        "\n",
        "```\n",
        "(52,)\n",
        "Hottest week: 26 · average max 31.4 °C\n",
        "Starts on: 2015-07-02\n",
        "```"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 44,
      "id": "e8787c78",
      "metadata": {
        "id": "e8787c78",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "d09a500d-8463-4f86-9ba5-3113ac2f32a8"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "(52,)\n",
            "Hottest week: 26 · average max 31.4 °C\n",
            "Starts on: 2015-07-02 00:00:00\n"
          ]
        }
      ],
      "source": [
        "mask = w[\"year\"]==2015\n",
        "t15 = w.loc[mask,\"temp_max\"].to_numpy()\n",
        "weekly15 = t15[:364].reshape(52,7).mean(axis=1)\n",
        "print(weekly15.shape)\n",
        "print(\"Hottest week:\",np.argmax(weekly15),\"· average max\",round(weekly15.max(),1),\"°C\")\n",
        "print(\"Starts on:\",w.loc[w[\"year\"]==2015,\"date\"].iloc[26*7])"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "837efbda",
      "metadata": {
        "id": "837efbda"
      },
      "source": [
        "### Task 5 — Monthly averages with groupby\n",
        "\n",
        "Now use all four years.\n",
        "\n",
        "1. Compute the average `temp_max` for each `month` with `groupby`. Store it in `monthly` (no rounding) and print it rounded to 1 decimal.\n",
        "2. Print the **warmest month** with `idxmax()`.\n",
        "3. Print the difference between the warmest and the coldest monthly average (1 decimal).\n",
        "\n",
        "**Expected result** (the table first, then)\n",
        "\n",
        "```\n",
        "month\n",
        "1      8.2\n",
        "2      9.9\n",
        "...\n",
        "12     8.2\n",
        "Name: temp_max, dtype: float64\n",
        "Warmest month: 8\n",
        "Difference: 17.9 °C\n",
        "```"
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 46,
      "id": "71c1629b",
      "metadata": {
        "id": "71c1629b",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "34e02998-6a66-411e-b515-0e13993ad9a5"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "month\n",
            "1      8.2\n",
            "2      9.9\n",
            "3     12.4\n",
            "4     15.0\n",
            "5     19.3\n",
            "6     22.4\n",
            "7     26.0\n",
            "8     26.1\n",
            "9     21.9\n",
            "10    16.4\n",
            "11    11.0\n",
            "12     8.2\n",
            "Name: temp_max, dtype: float64\n",
            "Warmest month: 8\n",
            "Difference: 17.9 °C\n"
          ]
        }
      ],
      "source": [
        "monthly = w.groupby(\"month\")[\"temp_max\"].mean()\n",
        "print(monthly.round(1))\n",
        "print(\"Warmest month:\", monthly.idxmax())\n",
        "print(f\"Difference: {monthly.max() - monthly.min():.1f} °C\")"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "39a23738",
      "metadata": {
        "id": "39a23738"
      },
      "source": [
        "### Task 6 — Five questions for readers\n",
        "\n",
        "Answer each question with **the code that produces the answer** and **one clear sentence** in the text cell under it. Store each answer in the variable named in the question — the check cell uses them.\n",
        "\n",
        "A good sentence uses the number and its unit: *\"2014 was the wettest year, with 1,232.8 mm of precipitation.\"* — not *\"2014.\"*"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "5b4b7d21",
      "metadata": {
        "id": "5b4b7d21"
      },
      "source": [
        "**Q1 · Which year had the most precipitation in total?** Store the year in `q1` (a number such as `2012`).\n",
        "\n",
        "*Hint:* `groupby(\"year\")`, then `sum()`, then `idxmax()`."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 48,
      "id": "2810d688",
      "metadata": {
        "id": "2810d688",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "f670d208-a281-47f0-93c2-1758da261b05"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "2014\n"
          ]
        }
      ],
      "source": [
        "q1 =w.groupby(\"year\")[\"precipitation\"].sum().idxmax()\n",
        "print(q1)"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "9537d382",
      "metadata": {
        "id": "9537d382"
      },
      "source": [
        "**Answer Q1:** *(one sentence)*"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "cb07e08d",
      "metadata": {
        "id": "cb07e08d"
      },
      "source": [
        "**Q2 · How many days reached 30 °C or more and were labelled `sun`?** Store the count in `q2`."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 50,
      "id": "9b208c79",
      "metadata": {
        "id": "9b208c79",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "71694b6c-0e21-47cb-8553-21379cfb42c7"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "58\n"
          ]
        }
      ],
      "source": [
        "q2 = w.loc[(w[\"temp_max\"]>=30) & (w[\"weather\"]==\"sun\"),\"temp_max\"].count()\n",
        "print(q2)"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "fb4caf2b",
      "metadata": {
        "id": "fb4caf2b"
      },
      "source": [
        "**Answer Q2:** *(one sentence)*"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "4e525ebc",
      "metadata": {
        "id": "4e525ebc"
      },
      "source": [
        "**Q3 · On which kind of day is the gap between the day's maximum and minimum temperature largest, on average?**\n",
        "\n",
        "Add a column `temp_range` = `temp_max - temp_min`, then compare its mean across `weather` labels. Store the label in `q3` (text such as `\"rain\"`)."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 33,
      "id": "61807111",
      "metadata": {
        "id": "61807111",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "249a22a7-1f7c-49cc-f4d7-ff3e6a1e3e8c"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "sun\n"
          ]
        }
      ],
      "source": [
        "w[\"temp_range\"] = w[\"temp_max\"] - w[\"temp_min\"]\n",
        "q3 = w.groupby(\"weather\")[\"temp_range\"].mean().idxmax()\n",
        "print(q3)"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "5c7f714c",
      "metadata": {
        "id": "5c7f714c"
      },
      "source": [
        "**Answer Q3:** *(one sentence)*"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "0a350112",
      "metadata": {
        "id": "0a350112"
      },
      "source": [
        "**Q4 · Which weather label has the highest average wind speed?** Store the label in `q4`."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 36,
      "id": "ba6bb695",
      "metadata": {
        "id": "ba6bb695",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "d9e21705-9b63-4b76-cbd9-69c1ce7e0fb8"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "snow\n"
          ]
        }
      ],
      "source": [
        "q4 = w.groupby(\"weather\")[\"wind\"].mean().idxmax()\n",
        "print(q4)"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "da2221cc",
      "metadata": {
        "id": "da2221cc"
      },
      "source": [
        "**Answer Q4:** *(one sentence)*"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "7919f07e",
      "metadata": {
        "id": "7919f07e"
      },
      "source": [
        "**Q5 · What percentage of December days (all four years) had no precipitation at all?** Store the percentage, rounded to 1 decimal, in `q5`.\n",
        "\n",
        "*Hint:* filter December first, then use the mean-of-a-mask trick from Task 2."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 52,
      "id": "c2f30e77",
      "metadata": {
        "id": "c2f30e77",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "11cb095a-e33b-486d-c959-4719a9b4e023"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "34.7\n"
          ]
        }
      ],
      "source": [
        "dec = w.loc[w[\"month\"] == 12]\n",
        "q5 = round((dec[\"precipitation\"] == 0).mean() * 100, 1)\n",
        "print(q5)"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "4e117750",
      "metadata": {
        "id": "4e117750"
      },
      "source": [
        "**Answer Q5:** *(one sentence)*"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "1aa484f1",
      "metadata": {
        "id": "1aa484f1"
      },
      "source": [
        "### ✅ A04 check cell\n",
        "\n",
        "Run this cell after finishing Tasks 1–6. **Do not change it.** If a check fails, the message tells you which task to fix. The check cell cannot read your sentences — your instructor will."
      ]
    },
    {
      "cell_type": "code",
      "execution_count": 53,
      "id": "fa543957",
      "metadata": {
        "id": "fa543957",
        "colab": {
          "base_uri": "https://localhost:8080/"
        },
        "outputId": "ea9c26b2-f92d-4644-88e4-cb1d6af6354d"
      },
      "outputs": [
        {
          "output_type": "stream",
          "name": "stdout",
          "text": [
            "All checks passed ✅\n"
          ]
        }
      ],
      "source": [
        "# A04 check cell — do not change this cell.\n",
        "assert len(w) == 1461 and {\"year\", \"month\"} <= set(w.columns), \"Task 1: add the year and month columns (and keep all 1,461 rows)\"\n",
        "assert str(w[\"date\"].dtype).startswith(\"datetime64\"), \"Task 1: convert date with pd.to_datetime\"\n",
        "assert isinstance(t15, np.ndarray) and t15.shape == (365,), \"Task 2: t15 must be a NumPy array with the 365 days of 2015\"\n",
        "assert hot15.sum() == 65, \"Task 2: hot15 is the mask for days above 25 °C\"\n",
        "assert abs(z15.mean()) < 1e-9 and abs(z15.std() - 1) < 1e-9, \"Task 3: z15 = (t15 - mean) / std\"\n",
        "assert scaled15.min() == 0 and scaled15.max() == 1, \"Task 3: scaled15 = (t15 - min) / (max - min)\"\n",
        "assert weekly15.shape == (52,) and weekly15.argmax() == 26, \"Task 4: reshape the first 364 days into 52 rows of 7, then mean(axis=1)\"\n",
        "assert monthly.idxmax() == 8 and len(monthly) == 12, \"Task 5: group all four years by month\"\n",
        "assert q1 == 2014, \"Q1: sum precipitation per year, then idxmax()\"\n",
        "assert q2 == 58, \"Q2: combine the two conditions with & and brackets\"\n",
        "assert q3 == \"sun\", \"Q3: add temp_range, then group by weather\"\n",
        "assert q4 == \"snow\", \"Q4: group wind by weather\"\n",
        "assert q5 == 34.7, \"Q5: filter December, then the mean of the no-precipitation mask × 100, rounded to 1 decimal\"\n",
        "print(\"All checks passed ✅\")"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "8248d7fc",
      "metadata": {
        "id": "8248d7fc"
      },
      "source": [
        "## ⭐ Extra exercise — The biggest one-day change (bonus +0.5)\n",
        "\n",
        "`np.diff(t15)` gives the change from each day to the next (364 values) **without a loop**.\n",
        "\n",
        "1. Store the changes in `change15`.\n",
        "2. Find the position of the **biggest change in either direction** — use `np.abs()` and `argmax()`.\n",
        "3. Print the change (1 decimal) and the two dates it happened between.\n",
        "\n",
        "**Expected result**\n",
        "\n",
        "```\n",
        "Biggest change: -10.0 °C\n",
        "From 2015-08-13 to 2015-08-14\n",
        "```"
      ]
    },
    {
      "cell_type": "markdown",
      "id": "d54ef9b0",
      "metadata": {
        "id": "d54ef9b0"
      },
      "source": [
        "## 📁 Upload A04 to your track repository (about 10 minutes)\n",
        "\n",
        "In S04 you created your repository **`gdg-cic-data-science-track`**. Every assignment from now on goes into its own folder there. You only need the GitHub **website**.\n",
        "\n",
        "**Didn't create it in the session?** Do this first:\n",
        "1. On github.com click **New repository**. Name: `gdg-cic-data-science-track`. Choose **Public**. Click **Create repository**.\n",
        "2. Download `gdg-cic-data-science-track_TEMPLATE.zip` from Classroom and unzip it.\n",
        "3. In your new repository click **uploading an existing file**. Open the unzipped folder, select **everything inside it** (README.md and the four folders) and drag it onto the page. Message: `Add track structure` → **Commit changes**.\n",
        "4. Edit `README.md` (✏️ pencil): put your name and year in the first lines → **Commit changes**.\n",
        "\n",
        "**Upload A04:**\n",
        "1. In Colab: **Runtime › Restart session and run all**, then **File › Download › Download .ipynb**.\n",
        "2. In your repository open **assignments › A04_Weather_Analyst** → **Add file › Upload files** → drop the `.ipynb` → message `Add A04 Weather Analyst` → **Commit changes**.\n",
        "3. Optional but nice: upload A01–A03 into their folders the same way.\n",
        "4. **Test the link:** open your repository in a **private / incognito window**. A 404 page means it is private or the link is wrong.\n",
        "\n",
        "> **Public means public.** Never put API keys, passwords, phone numbers or student IDs in a notebook or a repository.\n",
        "\n",
        "### 🎮 Codédex — Git & GitHub, Chapter 1: *Your First Repo* (6 short exercises)\n",
        "At [codedex.io/git-github](https://www.codedex.io/git-github), sign up free and complete **Chapter 1** (Introduction → Read Me). It teaches the same ideas with real Git commands on your own computer. You need Git installed: on Windows install it from [git-scm.com](https://git-scm.com/downloads) and use **Git Bash**; on a Mac type `git --version` in Terminal. Post a screenshot of your finished chapter in Classroom."
      ]
    },
    {
      "cell_type": "markdown",
      "id": "347fe4f2",
      "metadata": {
        "id": "347fe4f2"
      },
      "source": [
        "## Submission Checklist\n",
        "\n",
        "- [ ] I completed all 10 warm-up exercises.\n",
        "- [ ] I completed all 6 A04 tasks **without loops**.\n",
        "- [ ] I wrote one clear sentence with a number and a unit for each of Q1–Q5.\n",
        "- [ ] The **A04 check cell** prints `All checks passed ✅`.\n",
        "- [ ] I completed the one-day-change exercise (bonus).\n",
        "- [ ] I ran **Runtime › Restart session and run all** and checked the results.\n",
        "- [ ] I saved the notebook in Google Drive and set sharing to **Anyone with the link — Viewer**.\n",
        "- [ ] My public repository `gdg-cic-data-science-track` has the track structure, my name in the README, and A04 in `assignments/A04_Weather_Analyst/`.\n",
        "- [ ] I opened the repository link in a private window and it works.\n",
        "- [ ] I finished Codédex Git & GitHub Chapter 1 and posted the screenshot.\n",
        "- [ ] I submitted **both links** (Colab + repository) in Google Classroom.\n",
        "\n",
        "**Deadline: Thursday, December 3, 2026, at 11:59 PM (Egypt time).**"
      ]
    }
  ],
  "metadata": {
    "colab": {
      "provenance": []
    },
    "kernelspec": {
      "display_name": "Python 3",
      "name": "python3"
    },
    "language_info": {
      "name": "python"
    }
  },
  "nbformat": 4,
  "nbformat_minor": 5
}
