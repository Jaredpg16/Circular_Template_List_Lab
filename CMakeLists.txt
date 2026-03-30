cmake_minimum_required(VERSION 4.0)
project(Circular_Template_List_Lab)

set(CMAKE_CXX_STANDARD 20)

add_executable(Circular_Template_List_Lab main.cpp
        Media.cpp
        Media.h
        Song.cpp
        Song.h
        Podcast.cpp
        Podcast.h
        LinkedList.cpp
        LinkedList.h)