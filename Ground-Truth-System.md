During experiments, ground truth data is required to compare the perceived performance of the spacecraft to its actual performance. For this reason, a PhaseSpace X2E camera system was purchased. It consists of 8 cameras that are positioned around the lab, facing the granite table. All 8 cameras are connected to a provided server that processes the output from the 8 cameras, and returns the resolved position and attitude of the spacecraft platforms, in real time, at 240 Hz. It is important to have multiple cameras covering each section of the table. Therefore, a symmetric camera arrangement was used, shown in Figure~\ref{fig:phasespace}. This technique ensures at least three cameras can see all locations on the table.

\begin{figure}[]
\centering
\includegraphics[width=0.5\linewidth]{figs/APP/phasespace}
\caption{Camera positioning to ensure even coverage across the table. The black circles represent the cameras, and the red cones represent the field of view of each camera.}
\label{fig:phasespace}
\end{figure}

A picture of the lab is shown in Figure~\ref{fig:app_lab}, where the black PhaseSpace cameras are clearly visible.

\begin{figure}[h!] % case 1 rates
	\centering
	\includegraphics[width=0.9\linewidth]{figs/chap3/Lab_View}
	\caption{Overview of the Spacecraft Robotics and Control Laboratory. The black PhaseSpace cameras can be seen surrounding the lab.}
	\label{fig:app_lab}
\end{figure}

The camera with the antenna communicates with the Microdrivers (battery packs) that turn on and off the LEDs mounted on the platforms. The Microdrivers, shown in Figure~\ref{fig:stylus}, are turned on by pressing the white button. To turn off a Microdriver, press and hold the white button until the light no longer blinks (about 10 seconds).

\begin{figure}[h!] % case 1 rates
	\centering
	\includegraphics[width=0.5\linewidth]{figs/APP/stylus}
	\caption{PhaseSpace Microdriver controlling the tracking LEDs.}
	\label{fig:stylus}
\end{figure}

The microdrivers are assigned to each platform through software. The ID numbers associated with each platform are shown in Table~\ref{tab:phasespaceIDs}

\begin{table}
\centering
\caption{Phasespace platform software ID numbers.}
\begin{tabular}{cc}
\hline
Platform & PhaseSpace ID \\
\hline 
RED & 1 \\
BLACK & 2  \\
Drone & 3 \\
\hline
\end{tabular}
\label{tab:phasespaceIDs}
\end{table}

Any Microdriver can be used for any platform, as long as its ID is set to the correct one for that platform. To set the ID of any Microdriver, follow the steps listed below:
\begin{enumerate}
\item{Open the PhaseSpace Configuration Manager at 192.168.0.109.}
\item{Login - user: admin, password: phasespace.}
\item{Click the ``LED Devices'' tab.}
\item{Click ``Scan \& Monitor Devices''.}
\item{Click ``Scan''. Ensure the Microdrivers are turned on. They should be recognized by the software under the Microdrivers heading.}
\item{The current Microdriver software ID numbers are listed on the right of the screen. \textbf{The Microdriver with software ID\#1 must be used on the RED platform}. Identify the Microdrivers by matching the Hardware ID with the Hardware ID number written on each Microdriver.}
\item{To change the software ID number of a Microdriver, click ``edit IDs'' when the desired Microdrivers are connected to the system.}
\item{Edit the software ID numbers to your preference.}
\item{Select the check boxes beside the Microdriver Hardware ID and then click ``Force Encode Selected'' to upload the new software IDs to the Microdrivers.} 
\end{enumerate}

This way, if a Microdriver fails, another one can easily take its place by simply changing the software ID. 

To pair a new Microdriver to the system, follow the above steps to enter ``Scan'' mode. Then, click and hold the white button on the Microdriver until the LED flashes 3 times. This puts the Microdriver into pairing mode and will be detected by the PhaseSpace system.

Once the cameras are installed and the microdrivers are paired, the system needs to be calibrated. This is done by moving an object with a known size through the field of view of all the cameras. A wand is provided by PhaseSpace and is used to calibrate and align the camera system.
