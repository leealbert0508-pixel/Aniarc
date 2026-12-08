# Aniarc

Aniarc is 2D animation analysis tool. It helps animators study motion arcs, timing, and spacing over reference by placing dots across frames and visualizing their trajectories and keyframe changes on a timeline.

## Links

**Demo Video**: <https://youtu.be/bl6I_b30un0>

**GitHub Repository**: https://github.com/leealbert0508-pixel/Aniarc

## Introduction & Features

When analyzing reference animation, animators often have to open full animation software just to draw tracking dots frame by frame and export the result. Aniarc make this easiler.

Users can play and pause the video, as well as step through it frame by frame using the left and right arrow keys. They can also place dots and draw curves on the screen to observe the timing, spacing, and motion arcs in the video. In addition, different colored dots can be used to distinguish separate movements, such as head motion, body motion arcs, or secondary animation.

## Repository Structure

`src/project.py`: The main application script containing `main()`, the `Dot` class, media loading (`load_seq`, `load_video`), held-dot calculation (`held_dots`), motion-frame detection (`get_motion_frames`), trail rendering (`draw_trail`), and UI event handling.

`requirements.txt`: Lists the third-party Python dependencies required to run the program.

`proposal.md`: The initial project proposal outlining goals, core ideas, and weekly milestones.

`README.md`: Project documentation, links, and usage overview.

## Future Improvements
The biggest regret for this project is that I was unable to finish the video export feature, which I plan to complete in the future. I also intend to refine other features, such as the timeline, keyframe colors, and more.